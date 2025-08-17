# On Chain Test Case Documentation

## Table of Contents

### Info
- [Test Environment](#test-environment)
- [Environment Setup](#environment-setup)
- [Running Tests](#running-tests)

### Test Cases
1. [T1: Init, Update, and Cancel](#t1-init-update-and-cancel) ✅
2. [T2: Init, Accept, Default](#t2-init-accept-default) ✅
3. [T3: Complete Payment Flow(0 Interest) ](#t3-complete-payment-flow-0-interest) ✅
4. [T4: Complete Payment Flow (w/ Interest)](#t4-complete-payment-flow-w-interest) ✅
5. [T5: Complete Payment Flow (w/ Interest & w/ Late Payment)](#t5-complete-payment-flow-w-interest--w-late-payment) ✅
6. [T6: Seller Deferment of Transfer Fee ](#t6-) ✅

## Setup

### Test Environment
- All tests run on Cardano Preview network
- Test wallets: 
    - <span style='color:#9B59B6'>Seller</span>
    - <span style='color:#3498DB'>Buyer</span>
- Test Case Initial Conditions: `tests/data/T<test_number>-datum.json`
- Automated Reports: `tests/reports/T<test_number>_<date>.txt`

### Environment Setup

In the `src` directory, set up a `.env` file with API keys then `cd` into the `src/tests` directory and run:

`./Setup.sh`

This will generate a <span style='color:#9B59B6'>Seller</span>  and <span style='color:#3498DB'>Buyer</span>  wallet. It will prompt you on how to obtain testnet ADA. It should automatically update the datum (initial state) files in `src/tests/data` with the test tokens that were minted.

### Running Tests

Once the setup has been successfully executed, run this command to begin a full onchain test:

`./Full_Test.sh`

*Note:* that this executes transactions on the chain and will take a long time to complete, however term intervals are set to minimize wait time to about 5 and 10 minutes. To execute individual tests, simply execute a test as follows:

`./T1.sh`

## T1: Init, Update, and Cancel
Tests <span style='color:#9B59B6'>Seller</span>'s ability to initialize a contract, modify the terms of the contract, and cancel before <span style='color:#3498DB'>Buyer</span>  acceptance.


**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with default terms
2. <span style='color:#9B59B6'>Seller</span>  updates contract with new terms
3. <span style='color:#9B59B6'>Seller</span>  cancels contract and retrieves asset

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints Collateral Token to <span style='color:#9B59B6'>Seller</span>  wallet
- Contract terms are updated with Collateral Token used an authentication mechanism and Base Asset remains at contract address
- Terminates contract by setting amount owed to zero, burning the Collateral Token, and returning Base Asset to <span style='color:#9B59B6'>Seller</span>  wallet

**Initial Conditions:**

*Note*: For brevity, some fields not shown, each datum in full can be found in `data/T<num>-datum.json`

```json
{
  "buyer":                      null, // No Buyer Reservation
  "base_asset": { ... },              // Sample Generated Token
  "terms": {
    "principal":           100000000, // 100 ADA
    "apr":                      2000, // 20% 
    "frequency":               35063, // 15 minute terms
    "installments":               10, // 10 payment cycles
    "time":                     null, // inactive
    "fees":         {
      "late_fee":            5000000, // 5 ADA
      "transfer_fee_seller": 5000000, // 5 ADA
      "transfer_fee_buyer":        0, // 0 ADA
      "referral_fee":              0, // 0 ADA
      "referral_fee_addr":      null  // undefined
    }
  },
  ...
}
```

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T1_2025-01-10_082151.txt](reports/T1_2025-01-10_082151.txt)

## T2: Init, Accept, Default
Tests a <span style='color:#3498DB'>Buyer</span>'s ability to accept the contract and <span style='color:#9B59B6'>Seller</span>'s ability to claim default claiming and reclaim base token using collateral.

**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with asset and terms
2. <span style='color:#3498DB'>Buyer</span>  accepts contract with initial payment
3. Wait for default period (missed payments)
4. <span style='color:#9B59B6'>Seller</span>  claims collateral after default period

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints Collateral Token to <span style='color:#9B59B6'>Seller</span> wallet
- <span style='color:#3498DB'>Buyer</span> accepts the terms of the contract with an initial payment toward the balance, sets `last payment` information start `time` in terms, and mints a Liability Token
- <span style='color:#9B59B6'>Seller</span>  can claim Base Asset after default boundary by setting amount owed to zero and burning the Collateral Token

**Initial Conditions:**

```json
{
  "buyer":                      null, // No Buyer Reservation
  "base_asset": { ... },              // Sample Generated Token
  "terms": {
    "principal":           100000000, // 100 ADA
    "apr":                       800, // 8% 
    "frequency":              525600, // 10 minute terms
    "installments":               10, // 10 payment cycles
    "time":                     null, // inactive
    "fees":         {
      "late_fee":            5000000, // 5 ADA
      "transfer_fee_seller": 5000000, // 5 ADA
      "transfer_fee_buyer":        0, // 0 ADA
      "referral_fee":              0, // 0 ADA
      "referral_fee_addr":      null  // undefined
  },
  ...
}
```

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T2_2025-01-11_191609.txt](reports/T2_2025-01-11_191609.txt)

## T3: Complete Payment Flow (0 Interest)
Tests successful contract completion without interest.

**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with asset and terms
2. <span style='color:#3498DB'>Buyer</span>  accepts contract with initial payment
3. <span style='color:#3498DB'>Buyer</span>  makes next installment payment
4. <span style='color:#3498DB'>Buyer</span>  makes final installment payment
5. <span style='color:#3498DB'>Buyer</span>  completes contract with claim to base asset
6. <span style='color:#9B59B6'>Seller</span>  claims payments made to contract

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints Collateral Token to <span style='color:#9B59B6'>Seller</span> wallet
- <span style='color:#3498DB'>Buyer</span> accepts the terms of the contract with an initial payment toward the balance, sets `last payment` information start `time` in terms, and mints a Liability Token
- <span style='color:#3498DB'>Buyer</span> can make payments toward the balance and updating `last payment` information and contract `balance`
- <span style='color:#3498DB'>Buyer</span> can claim the Base Asset by burning the Liability Token
- <span style='color:#9B59B6'>Seller</span> can collect the payments made to the contract address by using the Collateral Token as an authentication mechanism.

**Initial Conditions:**
```json
{
  "buyer":                      null, // No Buyer Reservation
  "base_asset": { ... },              // Sample Generated Token
  "terms": {
    "principal":            30000000, // 30 ADA
    "apr":                         0, // 0% 
    "frequency":              105189, // 5 minute terms
    "installments":                3, // 3 payment cycles
    "time":                     null, // inactive
    "fees":         {
      "late_fee":                  0, // 0 ADA
      "transfer_fee_seller": 5000000, // 5 ADA
      "transfer_fee_buyer":        0, // 0 ADA
      "referral_fee":              0, // 0 ADA
      "referral_fee_addr":      null // undefined
    }
  },
  ...
}
```

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T3_2025-01-18_190237](reports/T3_2025-01-18_190237.txt)


## T4: Complete Payment Flow (w/ Interest)
Tests successful contract completion with <span style='color:#9B59B6'>Seller</span>  collection.

**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with asset and terms
2. <span style='color:#3498DB'>Buyer</span>  accepts contract with initial payment
3. <span style='color:#3498DB'>Buyer</span>  makes next installment payment
4. <span style='color:#3498DB'>Buyer</span>  makes final installment payment
5. <span style='color:#3498DB'>Buyer</span>  completes contract with claim to base asset
6. <span style='color:#9B59B6'>Seller</span>  collects from contract

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints <span style='color:#9B59B6'>Collateral Token</span> to <span style='color:#9B59B6'>Seller</span> wallet
- <span style='color:#3498DB'>Buyer</span> accepts the terms of the contract with an initial payment toward the balance, sets `last payment` information start `time` in terms, and mints a <span style='color:#3498DB'>Liability Token</span> 
- <span style='color:#3498DB'>Buyer</span> can make payments toward the balance and updating `last payment` information and contract `balance`
- <span style='color:#3498DB'>Buyer</span> can claim the base token once the contract `balance` is less than or equal to 0 using the Liability Token as the authentication mechanism
- <span style='color:#9B59B6'>Seller</span> can collect the payments made to the contract using the Collateral Token as the authentication mechanism

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T4_2025-02-03_211253](reports/T4_2025-02-03_211253.txt)

## T5: Complete Payment Flow (w/ Interest & w/ Late Payment)
Tests successful contract completion with <span style='color:#9B59B6'>Seller</span>  collection.

**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with asset and terms
2. <span style='color:#3498DB'>Buyer</span>  accepts contract with initial payment
3. <span style='color:#9B59B6'>Seller</span>  collects from contract
4. <span style='color:#3498DB'>Buyer</span>  makes next installment payment (one whole term late)
5. <span style='color:#3498DB'>Buyer</span>  makes final installment payment
6. <span style='color:#3498DB'>Buyer</span>  completes contract with claim to base asset

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints Collateral Token to <span style='color:#9B59B6'>Seller</span> wallet
- <span style='color:#3498DB'>Buyer</span> accepts the terms of the contract with an initial payment toward the balance, sets `last payment` information start `time` in terms, and mints a Liability Token
- <span style='color:#3498DB'>Buyer</span> can make payments toward the balance and updating `last payment` information and contract `balance`
- <span style='color:#3498DB'>Buyer</span> can claim the base token once the contract `balance` is less than or equal to 0 using the Liability Token as the authentication mechanism
- <span style='color:#9B59B6'>Seller</span> can collect the payments made to the contract using the Collateral Token as the authentication mechanism

**Initial Conditions:**
```json
{
  "buyer":                      null, // No Buyer Reservation
  "base_asset": { ... },              // Sample Generated Token
  "terms": {
    "principal":            30000000, // 30 ADA
    "apr":                  51750000, // 517500.00% 
    "frequency":              105189, // 5 minute terms
    "installments":                3, // 3 payment cycles
    "time":                     null, // inactive
    "fees":         {
      "late_fee":                  0, // 0 ADA
      "transfer_fee_seller":       0, // 0 ADA
      "transfer_fee_buyer":  5000000, // 5 ADA
      "referral_fee":              0, // 0 ADA
      "referral_fee_addr":      null // undefined
    }
  },
  ...
}
```

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T5_2025-02-01_103937.txt](report/T5_2025-02-01_103937.txt)

## T6: Init, Guard Acceptance, Accept with Reservation

Tests ability to set an initiating buyer.

**Steps:**
1. <span style='color:#9B59B6'>Seller</span>  initializes contract with asset and terms
2. <span style='color:#3498DB'>Buyer</span> attempts to accept contract (expected fail)
3.  <span style='color:#9B59B6'>Seller</span> accepts the contract.

**Validation:**
- Contract initializes by sending base asset to contract eUTXO with datum and mints Collateral Token to <span style='color:#9B59B6'>Seller</span> wallet
- Contract acceptance is guarded by pre-defining the `buyer`

**Initial Conditions:**
```json
{
  "buyer":          <SELLER_ADDRESS>, // No Buyer Reservation
  "base_asset": { ... },              // Sample Generated Token
  "terms": {
    "principal":            30000000, // 30 ADA
    "apr":                         0, // 0% 
    "frequency":              105189, // 5 minute terms
    "installments":                3, // 3 payment cycles
    "time":                     null, // inactive
    "fees":         {
      "late_fee":                  0, // 0 ADA
      "transfer_fee_seller": 5000000, // 5 ADA
      "transfer_fee_buyer":        0, // 0 ADA
      "referral_fee":              0, // 0 ADA
      "referral_fee_addr":      null // undefined
    }
  },
  ...
}
```

**Status:** **<span style='color:green'>PASS</span>** ✅ 

**Report:** [reports/T6_2025-02-04_095518.txt](report/T6_2025-02-04_095518.txt)

