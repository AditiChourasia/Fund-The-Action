# Crowdfunding dApp

A decentralized crowdfunding platform built with Next.js, React, and Ethereum smart contracts. This application allows users to create funding campaigns, contribute to them, and manage the distribution of funds transparently on the blockchain.

## Features

-   **Create Campaigns:** Users can launch new crowdfunding campaigns with a minimum contribution goal.
-   **View Campaigns:** Browse and explore existing campaigns.
-   **Contribute to Campaigns:** Support campaigns by contributing Ether.
-   **Spending Requests:** Campaign managers can create requests to spend collected funds for specific purposes.
-   **Approve Requests:** Contributors to a campaign can vote to approve or reject spending requests.
-   **Transparent Fund Management:** All transactions and fund movements are recorded on the Ethereum blockchain, ensuring transparency and security.

## Tech Stack

-   **Frontend:**
    -   Next.js
    -   React
    -   Semantic UI React
-   **Blockchain:**
    -   Ethereum (Solidity for Smart Contracts)
-   **Wallet Interaction:**
    -   MetaMask (via `@metamask/detect-provider`)
-   **Smart Contract Interaction:**
    -   Web3.js
-   **Testing:**
    -   Mocha
-   **Local Development Blockchain:**
    -   Ganache (using `ganache-cli`)
-   **Deployment & Network Interaction:**
    -   Truffle HDWallet Provider (for deploying to testnets like Goerli, Sepolia, or Ethereum Mainnet)

## Prerequisites

Before you begin, ensure you have the following installed:

-   [Node.js](https://nodejs.org/) (which includes npm)
-   [MetaMask Browser Extension](https://metamask.io/) installed and configured.
-   For local development: [Ganache](https://trufflesuite.com/ganache/) or `ganache-cli`.
-   For deploying to a public testnet:
    -   An account with test Ether on a network like Goerli or Sepolia.
    -   An Infura or Alchemy API key and endpoint.

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd crowdfunding # Or your project's root directory name
```
*(Replace `<repository-url>` with the actual URL of this project's repository.)*

### 2. Install Dependencies

```bash
npm install
```

### 3. Compile Smart Contracts

The smart contracts need to be compiled into ABI and bytecode.

```bash
node ethereum/compile.js
```
This will create a `build` directory inside `ethereum/` containing the JSON interface files for your contracts.

### 4. Deploy Smart Contracts

**a. Local Development (using Ganache):**

1.  **Start Ganache:** Launch your Ganache GUI or run `ganache-cli` in a separate terminal.
2.  **Run Deployment Script:**
    ```bash
    node ethereum/deploy.js
    ```
    This script uses the `ethereum/config.js` file for the mnemonic. Ensure it's correctly set up for local development (Ganache usually provides a default mnemonic).
3.  **Update Factory Address:** After deployment, the script will output the address of the deployed `CampaignFactory` contract. Copy this address. You need to update the `ethereum/contractFactoryAddress.js` file with this new address:

    ```javascript
    // ethereum/contractFactoryAddress.js
    const address = 'YOUR_NEWLY_DEPLOYED_CAMPAIGN_FACTORY_ADDRESS_HERE';
    export default address;
    ```

**b. Public Testnet (e.g., Goerli, Sepolia):**

1.  **Configure Wallet and Network:**
    Edit the `ethereum/config.js` file. It should look something like this:

    ```javascript
    // ethereum/config.js
    module.exports = {
      mnemonic: 'your twelve word metamask recovery phrase here for the account you want to deploy from',
      infuraOrAlchemyLink: 'your infura or alchemy https link for the chosen testnet (e.g., Goerli)'
    };
    ```
    **VERY IMPORTANT SECURITY NOTE:** Never commit your actual mnemonic phrase to a public repository if this were a real project. For actual projects, use environment variables (e.g., via a `.env` file that is added to `.gitignore`) to store sensitive data like mnemonics and API keys.

2.  **Ensure Account has Test Ether:** Your account (derived from the mnemonic) must have enough test Ether on the chosen network to pay for gas fees for contract deployment.

3.  **Run Deployment Script:**
    ```bash
    node ethereum/deploy.js
    ```

4.  **Update Factory Address:**
    Similar to local deployment, the script will output the address of the deployed `CampaignFactory`. Copy this address and update `ethereum/contractFactoryAddress.js`:

    ```javascript
    // ethereum/contractFactoryAddress.js
    const address = 'YOUR_NEWLY_DEPLOYED_CAMPAIGN_FACTORY_ADDRESS_ON_TESTNET_HERE';
    export default address;
    ```

### 5. Run the Application

Once the dependencies are installed and smart contracts are deployed and their factory address is configured in the frontend:

```bash
npm run dev
```
The application should now be accessible at `http://localhost:3000`.

## Running Tests

To execute the project's automated tests:

```bash
npm run test
```
This command will run the tests defined in the `test/` directory (e.g., `test/Campaign.test.js`) using Mocha.
Ensure Ganache (or `ganache-cli`) is running before executing tests, as they will likely deploy and interact with contracts on a local test blockchain.

## Project Structure

```
.
├── .next/              # Next.js build artifacts
├── components/         # Reusable React UI components (e.g., Layout, Header)
├── ethereum/           # All Ethereum smart contract related files
│   ├── Contracts/      # Solidity source files (.sol) for Campaign and CampaignFactory
│   ├── build/          # Compiled contract artifacts (JSON ABI and bytecode)
│   ├── compile.js      # Node.js script to compile Solidity contracts using solc
│   ├── config.js       # Configuration for deployment (mnemonic, network URL) - **Gitignore this if it contains real secrets!**
│   ├── contractFactoryAddress.js # Stores the deployed CampaignFactory contract address for frontend use
│   ├── deploy.js       # Node.js script to deploy contracts to an Ethereum network
│   ├── factory.js      # Web3 instance of the deployed CampaignFactory, using the address from contractFactoryAddress.js
│   └── web3.js         # Web3 provider configuration (connects to MetaMask or a specified provider)
├── pages/              # Next.js page components, defining the application routes
│   ├── campaigns/      # Pages related to specific campaigns (show, new, requests)
│   └── index.js        # Homepage, lists campaigns
├── public/             # Static assets (if any, e.g., images)
├── test/               # Test files, primarily for smart contracts (e.g., Campaign.test.js)
├── .gitignore          # Specifies intentionally untracked files that Git should ignore
├── package-lock.json   # Records exact versions of dependencies
├── package.json        # Project metadata, dependencies, and scripts
├── routes.js           # Custom server-side routing for Next.js (using next-routes)
├── server.js           # Custom Next.js server setup to integrate with `next-routes`
└── README.md           # This file: information about the project
```

## How it Works

1.  **Smart Contracts (`CampaignFactory` & `Campaign`):**
    *   `CampaignFactory.sol`: A factory contract that deploys new instances of the `Campaign` contract. It keeps a list of all deployed campaigns.
    *   `Campaign.sol`: The main contract governing individual crowdfunding campaigns. It manages contributions, spending requests, and approvals.
        *   **Manager:** The creator of the campaign. Only the manager can create spending requests.
        *   **Minimum Contribution:** A minimum amount required to become an approver/contributor.
        *   **Contributors/Approvers:** Users who contribute at least the minimum amount. They can vote on spending requests.
        *   **Spending Requests:** Proposals by the manager to spend a certain amount of the campaign's funds to a specific recipient.
        *   **Approval Mechanism:** A request must be approved by a majority (>50%) of the contributors before the manager can finalize it and transfer the funds.

2.  **Frontend (Next.js/React):**
    *   The UI allows users to interact with the deployed smart contracts.
    *   `pages/index.js` fetches and displays a list of all campaigns from the `CampaignFactory`.
    *   Users can navigate to individual campaign pages (`pages/campaigns/show.js`) to see details, contribute, view spending requests, and approve them.
    *   New campaigns can be created via `pages/campaigns/new.js`.
    *   `web3.js` is configured to connect to the user's MetaMask provider, allowing them to interact with the blockchain.

## Contributing

Contributions are welcome! If you'd like to contribute:

1.  Fork the repository.
2.  Create a new branch for your feature or bug fix (`git checkout -b feature/your-feature-name`).
3.  Make your changes.
4.  Commit your changes (`git commit -m 'Add some feature'`).
5.  Push to the branch (`git push origin feature/your-feature-name`).
6.  Open a Pull Request.

Please ensure your code follows existing patterns and includes tests where appropriate.

## License

This project is licensed under the **ISC License**. You can find more details in the `package.json` file.
