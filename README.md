# vesting.tokamak.network

The vesting swap page is being retired. You can still swap your vesting tokens for TON directly on Etherscan.
베스팅 교환 화면은 문을 닫습니다. 베스팅 토큰은 Etherscan에서 직접 TON으로 바꿀 수 있습니다.

- [한국어 안내](#ko)
- [English guide](#en)

---

<a id="ko"></a>

# 베스팅 토큰을 Etherscan에서 TON으로 바꾸는 방법 (한국어)

Tokamak Network 베스팅 교환 화면은 문을 닫습니다. 화면이 없어도 교환 계약은 이더리움 메인넷에 그대로 있고, 누구의 허락도 필요 없이 Etherscan에서 직접 부를 수 있습니다. 이 글은 그 방법을 설명합니다.

## 0. 먼저 알아 둘 점

- **지금 교환할 수 있는 토큰은 MarketingTON(MTON)과 ReserveTON(RTON), 그리고 PrivateTON을 이미 맡겨 두고 교환하지 않은 경우뿐입니다.** SeedTON·StrategicTON은 모두 교환이 끝났고, TeamTON·AdvisorTON·BusinessTON·DaoTON은 남은 양이 0입니다.
- 교환 비율: **1 MTON = 1 TON**, **1 RTON = 50 TON**, **1 PrivateTON = 50 TON**. 잠금(베스팅) 기간은 모두 끝나서 가진 양 전체를 한 번에 바꿉니다.
- TON은 교환 금고(TONVault)에서 나옵니다. **금고에 남은 TON보다 많이 바꾸려 하면 거래 전체가 실패합니다**(일부만 받는 일은 없고, 가스비만 나갑니다). 거래 전에 아래 1-3에서 금고 잔액을 확인하세요.
- 필요한 것: 베스팅 토큰이 든 지갑(MetaMask 등), 가스비로 쓸 약간의 ETH.
- 멀티시그(Safe 같은 계약 지갑)에 토큰이 있다면 Etherscan 버튼으로는 안 됩니다. 그 지갑의 거래 만들기 기능에 아래와 같은 주소·함수·값을 넣으세요.
- 모든 주소는 아래 표에서 복사하세요. 다른 곳에서 받은 주소는 쓰지 마세요.

| 이름 | 주소 |
|---|---|
| StepSwapper (교환 계약) | `0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8` |
| VestingSwapper (PrivateTON 교환 계약) | `0x25c31C6f764c11fbe62B72e83a149771d6D70A61` |
| TONVault (TON 금고) | `0xf68C26aA86607C64b6a86dC2A987530eFd3ae941` |
| TON | `0x2be5e8c109e2197D077D13A82dAead6a9b3433C5` |
| MarketingTON (MTON) | `0xe3a87a9343D262F5f11280058ae807B45aa34669` |
| ReserveTON (RTON) | `0xd1F04aaD6582f6034f4e5709F2C09b147f3376c5` |
| PrivateTON | `0xA4Eac2a2EafF4a43E31B336406a6d618725032CC` |
| MTONMigrator (2020년 MTON 배분 계약) | `0x057D8a97Ec910D57D8CACbC48ea314B6Eb3dC289` |

## 1. 준비: 내 잔액과 금고 잔액 확인 (돈 안 듦)

1. `https://etherscan.io/address/<내 지갑 주소>` 에서 "Token Holdings"에 MTON, RTON이 있는지 봅니다.
2. 교환할 수 있는 양을 확인합니다. `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#readContract` → `releasableAmount` 에 `vestingToken` = 토큰 주소(MTON 또는 RTON), `beneficiary` = 내 지갑 주소를 넣고 Query. 나온 숫자는 소수점 없이 적힌 값입니다(18자리, 예: `228154792815305846417` = 228.154792815305846417 MTON). **이 숫자를 그대로 복사해 둡니다.**
3. 금고 잔액: `https://etherscan.io/address/0x2be5e8c109e2197D077D13A82dAead6a9b3433C5#readContract` → `balanceOf` 에 금고 주소 `0xf68C26aA86607C64b6a86dC2A987530eFd3ae941` 를 넣고 Query. 받을 TON(MTON은 같은 수, RTON·PrivateTON은 50배)보다 작으면 거래가 실패하니 진행하지 마세요.

## 2. MarketingTON(MTON) 바꾸기 — 거래 2번 (MTONMigrator에서 받을 것이 있으면 3번)

**2-0. (해당하는 분만) MTONMigrator에서 먼저 받기**
2020년 MTON 배분 때 MTONMigrator에 몫이 잡혀 있고 아직 받아 가지 않은 분은 지갑에 MTON이 없어 보입니다. 먼저 확인하세요.
1. `https://etherscan.io/address/0x057D8a97Ec910D57D8CACbC48ea314B6Eb3dC289#readContract` → `claimable` 에 내 주소를 넣고 Query. 0이면 2-1로 넘어갑니다.
2. 0보다 크면 같은 주소의 `#writeContract` → 지갑 연결 → `claimAll`(입력값 없음) → Write. 확정되면 MTON이 내 지갑으로 들어옵니다. 그다음 1-2부터 다시 확인하고 2-1로 갑니다.


**2-1. 사용 허락(approve)**
1. `https://etherscan.io/address/0xe3a87a9343D262F5f11280058ae807B45aa34669#writeContract` 를 엽니다.
2. "Connect to Web3"로 지갑을 연결합니다.
3. `approve` 를 펼쳐 `spender` = `0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8`(StepSwapper), `amount` = 1-2에서 복사한 숫자(소수점 없는 값 그대로)를 넣고 Write → 지갑에서 승인합니다.
   - `amount`에 "228.15"처럼 소수점을 넣으면 안 됩니다. 반드시 18자리까지 붙은 정수를 넣으세요.
   - 교환 계약은 **가진 MTON 전부**를 한 번에 가져가므로 `amount`는 잔액 전체 이상이어야 합니다.
4. 거래가 확정될 때까지 기다립니다.

**2-2. 교환(swap)**
1. `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#writeContract` 를 열고 지갑을 연결합니다.
2. `swap` 에 `vestingToken` = `0xe3a87a9343D262F5f11280058ae807B45aa34669`(MTON 주소)를 넣고 Write → 승인.
3. 끝나면 MTON은 0이 되고 같은 수의 TON이 들어옵니다.

## 3. ReserveTON(RTON) 바꾸기 — 거래 1번

approve가 필요 없습니다.
1. `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#writeContract` 에서 지갑을 연결합니다.
2. `swap` 에 `vestingToken` = `0xd1F04aaD6582f6034f4e5709F2C09b147f3376c5`(RTON 주소)를 넣고 Write → 승인.
3. RTON 1개당 TON 50개가 들어옵니다.

## 4. PrivateTON을 예전에 맡겨 두고 교환하지 않은 경우 — 거래 1번

예전 화면에서 "Deposit"만 하고 "Swap"을 안 했다면 PrivateTON이 VestingSwapper에 맡겨져 있습니다.
1. 확인: `https://etherscan.io/address/0x25c31C6f764c11fbe62B72e83a149771d6D70A61#readContract` → `releasableAmount` 에 `vestingToken` = PrivateTON 주소, `beneficiary` = 내 주소. 0보다 크면 교환할 것이 있습니다.
2. 같은 주소의 `#writeContract` → `swap` 에 `vestingToken` = `0xA4Eac2a2EafF4a43E31B336406a6d618725032CC` 를 넣고 Write.
3. 맡긴 PrivateTON 1개당 TON 50개가 들어옵니다.

## 5. 잘 안 될 때

- 지갑이 "거래가 실패할 것 같다"고 경고하면 보내지 마세요. 가장 흔한 이유는 (1) approve를 안 했거나 금액이 잔액보다 작음(MTON), (2) 금고 TON 부족, (3) 교환할 것이 없음(releasableAmount가 0)입니다.
- `swap`은 교환할 것이 0이어도 실패하지 않고 그냥 끝납니다(가스비만 나감). 먼저 1-2에서 확인하세요.
- 이 계약들은 관리자 권한이 영구히 없어진 상태라 누구도 비율·금고를 바꾸거나 멈출 수 없습니다. 재단도 거래를 대신 취소하거나 되돌려 줄 수 없습니다.

---

<a id="en"></a>

# How to swap vesting tokens for TON on Etherscan (English)

The Tokamak Network vesting swap page is being retired. The swap contracts are still live on Ethereum mainnet and anyone can call them directly from Etherscan without permission. This guide shows how.

## 0. Before you start

- **Only MarketingTON (MTON), ReserveTON (RTON), and PrivateTON that was already deposited but never swapped can still be swapped.** All SeedTON and StrategicTON have been swapped; TeamTON, AdvisorTON, BusinessTON and DaoTON have zero supply left.
- Rates: **1 MTON = 1 TON**, **1 RTON = 50 TON**, **1 PrivateTON = 50 TON**. All vesting periods have ended, so your whole balance is swapped at once.
- TON is paid from the swap vault (TONVault). **If the vault holds less TON than you are owed, the whole transaction fails** (no partial payout; you only lose gas). Check the vault balance in step 1-3 first.
- You need: the wallet holding the vesting tokens (e.g. MetaMask) and a little ETH for gas.
- If your tokens are in a contract wallet (e.g. a Safe multisig), the Etherscan buttons will not work. Use your wallet's transaction builder with the same address, function and values below.
- Copy addresses only from this table.

| Name | Address |
|---|---|
| StepSwapper (swap contract) | `0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8` |
| VestingSwapper (PrivateTON swap contract) | `0x25c31C6f764c11fbe62B72e83a149771d6D70A61` |
| TONVault (TON vault) | `0xf68C26aA86607C64b6a86dC2A987530eFd3ae941` |
| TON | `0x2be5e8c109e2197D077D13A82dAead6a9b3433C5` |
| MarketingTON (MTON) | `0xe3a87a9343D262F5f11280058ae807B45aa34669` |
| ReserveTON (RTON) | `0xd1F04aaD6582f6034f4e5709F2C09b147f3376c5` |
| PrivateTON | `0xA4Eac2a2EafF4a43E31B336406a6d618725032CC` |
| MTONMigrator (2020 MTON distribution contract) | `0x057D8a97Ec910D57D8CACbC48ea314B6Eb3dC289` |

## 1. Check your balance and the vault (free)

1. Open `https://etherscan.io/address/<your wallet>` and look for MTON or RTON under "Token Holdings".
2. Check the swappable amount: `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#readContract` → `releasableAmount`, with `vestingToken` = the token address (MTON or RTON) and `beneficiary` = your wallet, then Query. The result is a raw integer with 18 decimals (e.g. `228154792815305846417` = 228.154792815305846417 MTON). **Copy this number exactly.**
3. Vault balance: `https://etherscan.io/address/0x2be5e8c109e2197D077D13A82dAead6a9b3433C5#readContract` → `balanceOf` with `0xf68C26aA86607C64b6a86dC2A987530eFd3ae941`. If it is less than the TON you will receive (same amount for MTON, 50× for RTON and PrivateTON), do not proceed; the transaction will fail.

## 2. Swap MarketingTON (MTON) — two transactions (three if you have an MTONMigrator claim)

**2-0. (Only if this applies) Claim from MTONMigrator first**
If you were allocated MTON through MTONMigrator in 2020 and never claimed it, your wallet will show no MTON. Check first.
1. `https://etherscan.io/address/0x057D8a97Ec910D57D8CACbC48ea314B6Eb3dC289#readContract` → `claimable` with your address, then Query. If it is 0, go to 2-1.
2. If it is above 0, open `#writeContract` on the same address → connect wallet → `claimAll` (no inputs) → Write. Once confirmed, the MTON is in your wallet. Re-check step 1-2, then go to 2-1.


**2-1. Approve**
1. Open `https://etherscan.io/address/0xe3a87a9343D262F5f11280058ae807B45aa34669#writeContract`.
2. Click "Connect to Web3" and connect your wallet.
3. In `approve`, set `spender` = `0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8` (StepSwapper) and `amount` = the raw number from step 1-2, then Write and confirm in your wallet.
   - Do not enter a decimal such as "228.15". Enter the full integer including all 18 decimal places.
   - The swap takes **your entire MTON balance** at once, so `amount` must be at least your full balance.
4. Wait for the transaction to confirm.

**2-2. Swap**
1. Open `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#writeContract` and connect your wallet.
2. In `swap`, set `vestingToken` = `0xe3a87a9343D262F5f11280058ae807B45aa34669` (MTON), then Write and confirm.
3. Your MTON balance becomes 0 and you receive the same amount of TON.

## 3. Swap ReserveTON (RTON) — one transaction

No approval is needed.
1. Open `https://etherscan.io/address/0x8DB1fdfDa8D1024f8a5B5dCed5eC1918435F2fc8#writeContract` and connect your wallet.
2. In `swap`, set `vestingToken` = `0xd1F04aaD6582f6034f4e5709F2C09b147f3376c5` (RTON), then Write and confirm.
3. You receive 50 TON per RTON.

## 4. PrivateTON you deposited but never swapped — one transaction

If you clicked "Deposit" but not "Swap" on the old page, your PrivateTON is held by VestingSwapper.
1. Check: `https://etherscan.io/address/0x25c31C6f764c11fbe62B72e83a149771d6D70A61#readContract` → `releasableAmount` with `vestingToken` = PrivateTON address and `beneficiary` = your wallet. Anything above 0 can be swapped.
2. On the same address, `#writeContract` → `swap` with `vestingToken` = `0xA4Eac2a2EafF4a43E31B336406a6d618725032CC`, then Write.
3. You receive 50 TON per deposited PrivateTON.

## 5. Troubleshooting

- If your wallet warns that the transaction is likely to fail, do not send it. Common causes: (1) no approval, or an approval smaller than your balance (MTON); (2) not enough TON in the vault; (3) nothing to swap (`releasableAmount` is 0).
- `swap` does not fail when there is nothing to swap; it simply finishes and you pay gas. Check step 1-2 first.
- Admin rights on these contracts have been permanently renounced. Nobody, including the foundation, can change the rates or the vault, pause the contracts, or reverse a transaction.

---

# About this repository

Source code of the retired vesting swap page.

![img](https://github.com/tokamak-network/vesting.tokamak.network/blob/master/interface.png)
## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
