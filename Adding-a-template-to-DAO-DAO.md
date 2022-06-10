DAO DAO templates allow users to interact with the chain using a nice
UI instead of typing complex JSON incantations. For example, the JSON
for sending one Juno from a DAOs treasury looks like this:

```
{
	bank: {
		send: {
			amount: [{ denom: "ujuno", amount: "1000000" }],
			to_address: "receiver"
		}
	}
}
```

Making people type this out every time they'd like to spend some
tokens is a pain so we have a spend template. The spend template is a
little form wherein proposal creators can select a denom and an amount
and the relevant JSON will be generated for them. It looks something
like this:

<img width="760" alt="image" src="https://user-images.githubusercontent.com/30676292/172960385-69f0b865-a454-40b5-8a69-a6bda47366c6.png">

This is nice. What is also nice is that writing your own custom
template isn't too hard. Here we'll walk through the process of doing
that.

## A map of template code

The code related to templates can be found in the templates package in
`packages/templates` in the `dao-ui` repo. In that folder there are a
couple pieces:

- `index.tsx` holds a list of all the templates that are avaliable in
  the `templates` variable.
- `templates/*` holds all of the buisness logic related to each
  template.
- `components/*` holds all of the visual logic related to each
  template. This is where the UI code that renders a nice template
  form is held.

We split the business logic and visual logic into two parts because we
want to minimize the amount of dependency the visual logic has on the
particular state package we're using. For example, currently we fetch
all of our state directly from a RPC node, but down the line we may
want to switch over to using an indexer. If we did that swap we
wouldn't need to change any visual code as those components are
stateless and really could care less where state is coming from.

## The constituent parts of a template

A template in DAO DAO consists of four parts.

1. A `useDefaults` function. This function takes the address of the
   core DAO contract it is currently dealing with, fetches whatever
   state is would like, and then returns an object containing the
   default values the template ought to have.
2. A `useTransformToCosmos` function. This function takes an object
   with the same shape as the object returned by `useDefaults` and
   converts it to a JSON object that the underlying blockchain can
   parse and execute.
3. A `useDecodedCosmosMsg` function. This takes an object that the
   chain can execute and tries to convert it into an object in the
   same shape as `useDefaults` returns. If it can not it informs the
   caller that it could not find a match. This is used when rendering
   a proposal that has been created so that the associated messages
   can be rendered in the nice visual way.
4. A pretty form component that handles the business of collecting
   user input.

Once all of these parts are completed they are merged into a
`Template` type and added to the template list completing the
quadrinity and allowing the UI to show the template.

This is all a rather large number of words, so lets walk through an
example.

## An example

Here we'll be writing a template that handles the business of updating
the name, description, and image for a DAO. We'll call the template
"Update Info".

Our first step is to create a new `UpdateInfo.tsx` file in
`packages/templates/templates/`. We'll then inform the TypeScript
compiler that we would like this file to be included in the rest of
the application by adding the line

```tsx
export * from './UpdateInfo'
```

to `packages/templates/templates/index.tsx`.

Before we actually get to writing template code, we'll also want to
decide what fields we'd like our form to have. In this case, as we're
just updating the config of the DAO we can just give it the same shape
as the actual DAO config. We'll make that clear by creating a new type
at the top of `UpdateInfo.tsx`:

```tsx
import { ConfigResponse } from '@dao-dao/state/clients/cw-core'

type UpdateInfoData = ConfigResponse
```

With that done we can just move down our list of "constituent parts of
a template" to create it.

### `useDefaults`

For this particular template we'd like the default values to be the
values already being used by the DAO. That way proposal creators don't
need to bother with copying over all the stuff they aren't interested
in changing.

Because our data has the same shape as the data on chain, our
`useDefaults` function will just query for the state on-chain and
return it. We'll add that to the top of our `UpdateInfo.tsx` file:

```tsx
const useDefaults: UseDefaults<UpdateInfoData> = (coreAddress: string) => {
  const config = useRecoilValue(
    configSelector({ contractAddress: coreAddress })
  ) ?? {
    name: '',
    description: '',
    automatically_add_cw20s: true,
    automatically_add_cw721s: true,
  }
  // We should really never hit the ?? case. The configSelector only
  // returns undefined if the client can not be loaded. If the client
  // can not be loaded, everything else will go terribly wrong before
  // this breaks.
  return config
}
```

### `useTransformToCosmos`

Having defined the shape of our data we can write our
`useTransformToCosmos` method. Methods of this flavor take the address
of the DAO as an argument. What we'll want to do is convert our new
config into an `update_config` call on the DAO. This really isn't the
most complex affair:

```tsx
const useTransformToCosmos: UseTransformToCosmos<UpdateInfoData> = (
  coreAddress: string
) =>
  useCallback(
    (data: UpdateInfoData) =>
      makeWasmMessage({
        wasm: {
          execute: {
            contract_addr: coreAddress,
            funds: [],
            msg: {
              update_config: {
                config: data,
              },
            },
          },
        },
      }),
    [coreAddress]
  )
```

If you're not familiar with how on-chain messages work this may appear
a little arcane. Covering how all that works is a little out of scope
for this tutorial, but Callum's excellent [CosmWasm Zero To
Hero](https://github.com/Callum-A/cosmwasm-zero-to-hero) guide would
be a great place to look if you'd like to learn more.

### `useDecodedCosmosMsg`

This function is far and away the least interesting of all our
functions. Every one of these will have a similar shape and involve a
relative laborious process wherein the code checks that all the fields
if put together in `useTransformToCosmos` are present in the message
it's looking at. If they are all around, it informs the caller that it
has found a match and sends back the data that is used in the form. If
a field is missing or something is deemed to be fishy, the caller is
informed that there is no match.

The way that messages are decoded is that for each template this
method is called. The first template that informs the caller that it
has matched is then rendered. If not templates match then the raw JSON
is displayed. For our example it looks like this:

```tsx
const useDecodedCosmosMsg: UseDecodedCosmosMsg<UpdateInfoData> = (
  msg: Record<string, any>
) =>
  useMemo(
    () =>
      'wasm' in msg &&
      'execute' in msg.wasm &&
      'update_config' in msg.wasm.execute.msg &&
      'config' in msg.wasm.execute.msg.update_config &&
      'name' in msg.wasm.execute.msg.update_config.config &&
      'description' in msg.wasm.execute.msg.update_config.config &&
      'automatically_add_cw20s' in msg.wasm.execute.msg.update_config.config &&
      'automatically_add_cw721s' in msg.wasm.execute.msg.update_config.config
        ? {
            match: true,
            data: {
              name: msg.wasm.execute.msg.update_config.config.name,
              description:
                msg.wasm.execute.msg.update_config.config.description,

              // Only add image url if it is in the message.
              ...(!!msg.wasm.execute.msg.update_config.config.image_url && {
                image_url: msg.wasm.execute.msg.update_config.config.image_url,
              }),

              automatically_add_cw20s:
                msg.wasm.execute.msg.update_config.config
                  .automatically_add_cw20s,
              automatically_add_cw721s:
                msg.wasm.execute.msg.update_config.config
                  .automatically_add_cw721s,
            },
          }
        : { match: false },
    [msg]
  )
```

It's a bit of a chore.

### The component

The final, and most fun step in this whole process is to write the
visual part that the user will interact with. In the DAO DAO UI we use
[react-hook-form](https://react-hook-form.com/) for all of our
forms. If at any point you're confused by the form code, that's likely
the place to look.

We'll start our journey by creating a new `UpdateInfo.tsx` file in
`packages/templates/components/` and, as before, we'll inform
TypeScript we'd like it to be importable elsewhere by adding

```tsx
export * from './UpdateInfo'
```

to `packages/templates/components/index.tsx`.

Template components take a couple of arguments:

1. A `coreAddress` string. This is the address of the instantiated
   `cw-core` smart contract.
2. A `proposalId` number, potentially undefined. This will be the ID
   of the proposal when viewing an existing proposal, and undefined
   when creating a new one.
3. A `getLabel` function. This function takes the name of a field in
   your template data (for example, "name") and returns a label for
   that form field that react-hook-form can understand.
4. An `onRemove` function. This is a function provided by the caller
   that ought to be called when this template is removed from the
   template list by the proposal creator. Typically, this will be
   associated with some sort of `x` button on your template.
5. An `errors` object. This is just the [errors
   object](https://react-hook-form.com/api/useform/formstate) that
   react-hook-form uses. For example, to find if there are any errors
   for the name field we'd check the value of `errors?.name`.
6. A `readOnly` boolean. If this is true then your component should
   not allow the user to provide input. This is likely used when
   displaying existing proposals.
7. An `allTemplatesWithData` object array. This contains a list of
   all template keys and datasets in the proposal. One example of its
   use is when there are multiple instantiate templates, we can use
   the position (index) of each instantiate template in relation to
   the other instantiate templates to match template to instantiated
   contract address from the transaction log. Without access to the
   other template data and types, we would not be able to understand
   the effects of each template within the larger proposal context.
8. An `index` number. The index of this template in the list of all
   templates.

All templates are wrapped by react-hook-form's lovely
[`FormContext`](https://react-hook-form.com/api/useformcontext)
component as as such your template may call `useFormContext` to get a
variety of helpful methods for dealing with your form.

The `@dao-dao/ui` package contains a number of input components
designed to work quite well in situations like these. You can browse
them by taking a look at the files in `packages/ui/components/input/`.

Lets walk through an extremely simple template component to get a feel
for what this all looks like. In this example, say that we only
want to allow changing the name field on the DAO config. Our template
would then look something like this:

```tsx
export const UpdateInfoComponent: TemplateComponent = ({
  getLabel,
  errors,
  onRemove,
  readOnly,
}) => {
  const { register } = useFormContext()

  return (
    <TemplateCard
      emoji={<Emoji label="Info" symbol="ℹ️" />}
      onRemove={onRemove}
      title="Update Info"
    >
      <TextInput
        disabled={readOnly}
        error={errors?.name}
        label={getLabel('name')}
        placeholder="DAO name"
        register={register}
        validation={[validateRequired]}
      />
      <InputErrorMessage error={errors?.name} />
    </TemplateCard>
  )
}
```

Here we have a single `TextInput` component. It is associated with the
name field because it has the label `getLabel("name")` and if
`readOnly` is true it will be disabled. If you were to use this with
all of the parts we've discussed above you would actually have an
entirely functional DAO DAO template. Here's a quick FAQ of questions
this may raise:

**Q: How are default values filled in here?**

A: react-hook-form handles this. The caller will take the default
values returned earlier and tell it to fill in fields. So long as you
correctly use the `getLabel` function with your field names they will
all magically be filled in.

**Q: How does this actually get submitted?**

A: More magic. This form you're writing here is actually made to be
part of a much larger form. When that much larger form gets submitted
some code runs which calls `useTransformToCosmos` on all the data when
things are submitted.

## Closing thoughts

If you've made it this far you may be terribly confused. This isn't
your fault and is likely mostly to do with the fact that writing
tutorials is quite hard. The best way to figure all this out is to
just go write your own template!
