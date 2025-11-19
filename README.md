# Gift Voucher

## Project Description
The Gift Voucher contract enables the issuance and management of gift vouchers on the Stellar blockchain. It allows businesses to create and assign unique voucher codes to customer addresses, creating a secure and verifiable record of gift vouchers. This provides a transparent way to track voucher distribution and redemption eligibility. The contract uses minimal storage and logic to keep transaction costs low.

This contract is perfect for businesses, retailers, or service providers that want to issue gift vouchers in a secure and verifiable way. By storing vouchers on the blockchain, you create a tamper-proof system where vouchers cannot be forged or duplicated. Customers can verify their voucher ownership, and businesses can track voucher distribution and redemption transparently. This makes it ideal for gift card programs, promotional campaigns, loyalty rewards, or any scenario where vouchers need to be securely managed.

**Key Benefits:**
- **Tamper-Proof**: Vouchers cannot be forged or duplicated
- **Verifiable**: Customers can verify voucher ownership on the blockchain
- **Transparent Tracking**: Businesses can track voucher distribution and redemption
- **Secure**: Cryptographic security ensures voucher authenticity
- **Cost-Effective**: Low transaction costs for voucher management
- **Global Access**: Vouchers can be issued and verified from anywhere

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CBYNR2PYULXQ6USMYH2SGN2AZNWACQ5VXQ7BTAOFMEKO6TGMOVZST45V`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CBYNR2PYULXQ6USMYH2SGN2AZNWACQ5VXQ7BTAOFMEKO6TGMOVZST45V](https://stellar.expert/explorer/testnet/contract/CBYNR2PYULXQ6USMYH2SGN2AZNWACQ5VXQ7BTAOFMEKO6TGMOVZST45V)

## Features
- Simple getter function to retrieve voucher codes
- Simple setter function to issue vouchers
- Basic storage model using address-to-voucher mapping
- Minimal, gas-efficient logic

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-12.wasm \
  --source-account alice \
  --network testnet \
  --alias project-12
```


