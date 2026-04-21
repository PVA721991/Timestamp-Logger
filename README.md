# Timestamp-Logger
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract TimestampLogger {
    event ActionLogged(address indexed user, string action, uint256 timestamp);

    function logAction(string memory action) public {
        emit ActionLogged(msg.sender, action, block.timestamp);
    }

    function getCurrentTime() public view returns (uint256) {
        return block.timestamp;
    }
}
