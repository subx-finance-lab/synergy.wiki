According to [Kinsta](https://kinsta.com/wordpress-market-share/), WordPress powers over one-third of the web and hold a stunning 64% market share for content management systems (CMS). These statistics were vital in the team's decision to invest heavily in the WordPress ecosystem for Synergy. We have built an extensible plugin infrastructure that adapts for various use cases. 

### Synergy Core
The core plugin forms the foundations and is compulsory for any website planning to leverage the Synergy WordPress ecosystem. It provides Web3 integrations and log in via MetaMask and WalletConnect.

### Synergy Token Extension
The token extension enables website owners to verify a token is owned by a wallet. The plugin will deny users from logging in if zero tokens are owned.

**Additional extension plugins are currently in the works.**

# Installation
### System Requirements
* WordPress 4.6 or Higher
* PHP 5.6 or Higher
* `php-gmp` or `php-bcmath` PHP Extension Installed

### Download Plugins
* [Synergy Core v1.0.0](https://github.com/subx-finance-lab/synergy/releases/download/v1.0.0/synergy-core-1.0.0.zip)
* [Synergy Token Extension v1.0.0](https://github.com/subx-finance-lab/synergy/releases/download/v1.0.0/synergy-token-1.0.0.zip)

### Plugin Installation
Repeat the following steps for each plugin you are installing. Please install Synergy Core before installing any other extensions.

**1. Install Synergy plugin**

![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/installation/installation-1.png)

**2. Activate Synergy plugin when prompted**

![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/installation/installation-2.png)

# Usage
### Core
No configuration is required. A 'Log In With a Crypto Wallet' button will automatically appear.

![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/usage/usage-1.png)
![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/usage/usage-2.png)

### Token Extension Configuration
Please visit the Synergy Token Extension administrative panel as shown below. The following fields needs to be filled up:
* SUBX Synergy API Key - [Register for your API Key](https://github.com/subx-finance-lab/synergy/wiki/API-Key)
* Token's Contract Address
* Name of Token

![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/usage/usage-3.png)

# Advanced
### WordPress Shortcode
`[synergy_login_button]`

The shortcode above is available for all users that installed Synergy Core. The shortcode's button is designed to adapt to your current WordPress theme for a fluid user experience.

**Sample Usage**

![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/advanced/shortcode-1.png)
![](https://github.com/subx-finance-lab/synergy/blob/main/assets/wordpress/advanced/shortcode-2.png)