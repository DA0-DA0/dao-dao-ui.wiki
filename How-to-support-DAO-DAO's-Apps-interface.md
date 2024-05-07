In order to become an app in DAO DAO's Apps interface, follow this guide. This allows DAOs to use your app natively right from DAO DAO!

Here is an example of a DAO interacting with Osmosis to perform swaps:

<img width="1285" alt="Screenshot 2024-05-07 at 17 24 15" src="https://github.com/DA0-DA0/dao-dao-ui/assets/6721426/94d6a3f4-866d-44cd-ba7f-64148ed4bc26">

## Integration

Iframe wallet connection is powered by the [Cosmiframe](https://github.com/DA0-DA0/cosmiframe) package.

### Wallet adapter

The following wallet adapter libraries support Cosmiframe as a wallet option, so if you use one of them, you're already good to go!

#### Cosmos Kit

[Cosmos Kit](https://github.com/cosmology-tech/cosmos-kit) with `@cosmos-kit/core` version `>= 2.9.3`

The iframe wallet connection is automatically attempted if it detects it's being used within an iframe. You should not have to do anything other than install and set up the package.

#### Graz

[Graz](https://github.com/graz-sh/graz) version `>= v0.1.12`

Make sure to add a way to connect to the `WalletType.COSMIFRAME` wallet type wherever you display/register wallets. Ideally you set up autoconnect, which is described below.

### Manual integration

If you don't use one of the above adapters, you will need to integrate the iframe connection library directly. [Cosmiframe](https://github.com/DA0-DA0/cosmiframe) includes instructions in its README.

## Auto connect

Ideally your app detects when it is being used within an iframe and automatically uses Cosmiframe or connects to the Cosmiframe wallet in your adapter library. There are two mechanisms that are helpful here:

1. To detect if your app is being used within an iframe, you can simply check `window.self !== window.parent`.

2. To detect if your app is being used within DAO DAO specifically, you can perform the following call-and-response check, which DAO DAO is listening for and responds to accordingly:

```ts
const listener = ({ data }: MessageEvent) => {
  if (data === 'amDaoDao') {
    // AUTO CONNECT
  }
}

window.addEventListener('message', listener)

// Ask if parent is DAO DAO.
window.parent.postMessage('isDaoDao', '*')
```

### React example

In a React app, putting these together may look something like this:

```ts
useEffect(() => {
  if (typeof window === 'undefined' || window.self === window.parent) {
    return
  }

  const listener = ({ data }: MessageEvent) => {
    if (data === 'amDaoDao') {
      // AUTO CONNECT
    }
  }

  window.addEventListener('message', listener)

  // Ask if parent is DAO DAO.
  window.parent.postMessage('isDaoDao', '*')

  return () => {
    window.removeEventListener('message', listener)
  }
}, [])
```

## Testing

You can test your integration by visiting a DAO on a chain your app supports, visiting the Apps tab, and entering your app's URL in the Custom URL field.

Once you get it working, reach out to us on [our Discord](https://discord.daodao.zone) to request being added to our registered Apps library!
