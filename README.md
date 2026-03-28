# RequireExample.sol
Remix - Deploy Contract On Base Network RequireExample.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract RequireExample {
    function check(uint x) public pure {
        require(x > 10, "Must be > 10");
    }
}
