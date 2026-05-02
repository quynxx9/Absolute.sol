# Absolute.sol
Absolute.sol
pragma solidity ^0.8.20;
contract Absolute {
    function abs(int x) public pure returns(uint) {
        return uint(x >= 0 ? x : -x);
    }
}
