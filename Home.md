# Welcome to the aVa wiki!

## Our canisters.
URLs of backend canister via Candid interface:

    nft_container: https://a4gq6-oaaaa-aaaab-qaa4q-cai.raw.icp0.io/?id=6mt24-jaaaa-aaaal-qcaia-cai

    rep: https://a4gq6-oaaaa-aaaab-qaa4q-cai.raw.icp0.io/?id=4wpsa-xqaaa-aaaal-qcaha-cai

    ver: https://a4gq6-oaaaa-aaaab-qaa4q-cai.raw.icp0.io/?id=4rouu-2iaaa-aaaal-qcahq-cai


 **rep **- Reputation System, **ver **- Verification System


## What happens when creating aVa dNFT:

`@startuml`
`actor User`
`entity ReputationSystem`
`entity Verifier`
`entity DNFT`

`User -> ReputationSystem: send document`

`ReputationSystem -> ReputationSystem: update reputation balance`

`ReputationSystem -> Verifier: publish start balance`

`Verifier -> Verifier: update balance`

`User -> DNFT: mintDNFT(to, metadata)`

`DNFT -> DNFT: create dNFT`

`DNFT -> User: dNFT with metadata (start reputation balance value = 0)`

`User -> ReputationSystem: incrementBalance(account, increment)`

`ReputationSystem -> ReputationSystem: increment balance`

`ReputationSystem -> Verifier: publish new balance`

`Verifier -> Verifier: update balance`

`DNFT -> User: dNFT with metadata (new reputation balance value = 1)`

`@enduml`



