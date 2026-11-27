# Sample Technical Article — Reentrancy, Explained with Code

Reentrancy is the bug behind some of the largest losses in smart-contract
history, and it is also one of the easiest to prevent once you see the exact
moment it happens.

## The vulnerable pattern

A contract is re-entered when it hands control to an external address
**before** it has finished updating its own state:

```solidity
// VULNERABLE — do not use
function withdraw() external {
    uint256 amount = balances[msg.sender];
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok);
    balances[msg.sender] = 0; // state updated AFTER the external call
}
```

The external call lets the receiver run code. If the receiver is a contract,
its fallback function can call `withdraw()` again — and because
`balances[msg.sender]` is still untouched, the contract pays out a second
time. The attacker repeats this until the contract is drained or the call
stack runs out of gas.

## The fix: checks, effects, interactions

Reorder the function so all state changes happen **before** any external call:

```solidity
// FIXED — state first, interaction last
function withdraw() external {
    uint256 amount = balances[msg.sender];
    require(amount > 0);
    balances[msg.sender] = 0; // effect before interaction
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok);
}
```

Now a re-entrant call sees a balance of zero and gets nothing. For contracts
that cannot be restructured this way, a reentrancy guard (a mutex that blocks
nested entry) provides the same protection as a second line of defence.

## The one-sentence rule

Never let an external call observe — or act on — state your function has not
finished updating.

---

*Sample prepared by Zynth Labs, November 2026. Code examples are illustrative
and simplified; production contracts should also be reviewed against
cross-function and read-only reentrancy variants.*
