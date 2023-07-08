Want travelling parties to work in another system? Follow the guide below and use examples from https://github.com/watem/parties-dnd5e

When initialising your compatibility patch, you will want to wait for the base module to finish initialing using the provided `party-init` hook.
Likewise, if you need to wait for the base module to be ready, you can use the `party-ready` hook. 