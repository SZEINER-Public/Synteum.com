[Synteum documentation](../../README.md) / [Product guide](README.md)

# Vaults and hardware keys

What the personal vault, the Token vault and the project Vault keep, how Synteum protects the secrets, and how hardware keys work.

Last updated: 2026-11-28

Vaults keep passwords, tokens and other secrets with end-to-end encryption. You have a personal vault in your account, the workspace has a Token vault, and each project has a Vault.

## How your secrets are protected

![The Vault tab of the account](../assets/guide/vaults-and-hardware-keys/personal-vault.png)

- Your vault keys are made in your browser and reach our servers only in encrypted form. Our servers store only encrypted data.

  ![Create your vault on the Vault tab of the account](../assets/guide/vaults-and-hardware-keys/opt-create-vault.png)

- When a member leaves, Synteum removes their access at once.

  ![The Vault of a project](../assets/guide/vaults-and-hardware-keys/opt-project-vault.png)

- Synteum refuses to delete or move a project if that would leave secrets that nobody can open.
- Vault data is never copied to Google Drive.

## Organize

![The Vault of a project](../assets/guide/vaults-and-hardware-keys/project-vault.png)

You can sort entries into sets, categories and tags.

## Hardware keys

![The Token vault](../assets/guide/vaults-and-hardware-keys/token-vault.png)

- You can add a security key or a Flipper Zero to confirm that you hold it.
- A hardware key never opens a vault on its own.
- With the Synteum USB vault browser extension, the vault can read a token file from a USB drive.
