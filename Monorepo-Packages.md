# Monorepo Packages


<a id="orge06ed0b"></a>

## Web Apps (`/apps`)


<a id="org3127ad4"></a>

### [#A] `dapp` (or `daodao` )

Main multi-DAO web app (<https://daodao.zone>). Main purpose is pages and routing. Route and page parameters will be passed as props to `@da0-da0/sdk` components.


<a id="org418cd8e"></a>

### `single-dao-dapp` (or `create-dao-dapp`)

-   [#A] Short term

    Example single page DAO app that uses environment variables to decide which DAO to render. The contract address set in environment variables will be passed as props to `da0-da0/sdk` components.

-   [#B] Long term vision

    Similar to `create-react-app` this package will expose `npx create-dao-app` which will plop an example single page DAO app.


<a id="org562b44e"></a>

### [#C] `landing-page`

-   Long term

    Move existing landing page to it's own single page app that leverages exported components from `da0-da0/ui` or `da0-da0/sdk`. This will enable us to make marketing changes and iterate on the landing page separately from the application as their concerns are separate.


<a id="orga10f4a3"></a>

## Packages (`/packages`)


<a id="orgeaad48e"></a>

### `tsconfig`

Reusable `tsconfig` files for all of our packages with no dependencies. (This package was provided by turborepo example and modified to our existing config.)


<a id="org795462a"></a>

### `config`

Linting & formatting configuration for our packages with dependencies. We can also add jest unit test config here for reuse across our packages. (This package was provided by turborepo example and modified to our existing config.)


<a id="orgcb10aac"></a>

### `ui`

Stateless presentation components. This will also be used as a staging area for UI components that we can iterate on within DAODAO and decide to eventually push to `junoblocks`.


<a id="org8f29f25"></a>

### `icons`

Icons specific to DAODAO app.


<a id="org302331b"></a>

### `types`

Types specific to DAODAO app. Typescript types for smart contract will be published to npm from smart contract repo directly and imported into DAODAO.


<a id="orgf7a7b4c"></a>

### `utils`

Reusable functions. This will be the first package to which we add jest unit tests.


<a id="org42d9a64"></a>

### [#A] `sdk`

Stateful components that may fire queries. These will be the major building blocks of our main multi-DAO web app as well as used as the starting template for single page DAO app example.
Long term: Ideally we want exportable component that developers can add to their site as widgets. Ideas include: "stake my tokens in the DAO" and "Vote on proposal <blah>" with vote buttons


<a id="org4113d90"></a>

### [#B] `api`

-   Long term vision

    -   `da0-dao/api`
    
        API helper methods auto generated from JSON schema. Examples could include `getProposals(contractAddress: string)`
    
    -   `da0-da0/api/react`
    
        Exported `react-query` functions leveraging auto generated helper methods.


<a id="org02bfd9e"></a>

### [#B] `state`

-   Long term vision

    Exported helper methods for set/get state. We want the state library dependency to live here (currently recoil). If we switch go jotai we may want to import `da0-da0/api/react` here.


<a id="org82c705a"></a>

### `i18n`

`i18n` handles internationalization for the DAO DAO UI. That includes natural-language translations as well as numbers, dates, and times.

The reference translation is in `locales/en/translation.ts`. A translation guide can be found in the package's README.
