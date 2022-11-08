The DAO DAO UI is a monorepo, meaning that the UI is composed of independent projects that cohabitate in a single, shared repository.

## `/apps`

The projects in `/apps` stitch together all of the *other* packages in our repo to produce a coherent user experience.

| App                             | Summary                                                          |
| ------------------------------- | ---------------------------------------------------------------- |
| [`dapp`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/apps/dapp) | DAO DAO UI hosted at [https://daodao.zone](https://daodao.zone). |

## `/packages`

| Package                                                                                            | Summary                                                                                               |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [`config`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/config)       | Configurations for various dev tools.                                                                 |
| [`i18n`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/i18n)           | Translation system.                                                                                   |
| [`state`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/state)         | State retrieval and management for the DAO DAO UI.                                                    |
| [`stateful`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/stateful)   | Stateful components, hooks, and systems that access and manipulate live data.                         |
| [`stateless`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/stateless) | React components, React hooks, and other stateless rendering utilities which do not access live data. |
| [`storybook`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/storybook) | [Storybook](https://storybook.js.org/) server configuration.                                          |
| [`types`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/types)         | Types used across packages.                                                                           |
| [`utils`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/utils)         | Utility functions used across packages.                                                               |

Each package contains a README providing any relevant context and potentially a guide for using it. If you are looking to build on top of one of our adaptable systems, you will likely find what you are looking for in [`packages/stateful`](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/stateful). If you are unsure where to find something, feel free to ask in the `#frontend` channel of our [Discord](https://discord.gg/5uBMNMy4UR).
