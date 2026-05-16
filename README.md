# Realm
Realm Clash
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/access/Ownable.sol";

contract RealmClash is Ownable {

    uint256 public constant REALM_PRICE = 0.0015 ether;

    struct Realm {
        string name;
        uint16 farmLevel;      // Resource production
        uint16 towerLevel;     // Attack power
        uint16 academyLevel;   // Defense & Knowledge
        uint16 wallLevel;      // Defense
        uint256 lastClaim;     // Last resource claim timestamp
        uint256 resources;     // Current resources
        uint256 wins;
        uint256 losses;
    }

    mapping(address => Realm) public realms;
    mapping(address => bool) public hasRealm;

    address[] public leaderboard;

    event RealmCreated(address indexed owner, string name);
    event BuildingUpgraded(address indexed owner, string building, uint16 newLevel);
    event AttackResult(address indexed attacker, address indexed defender, bool won, uint256 resourcesStolen);
    event ResourcesClaimed(address indexed owner, uint256 amount);

    constructor() Ownable(msg.sender) {}

    /// @notice Create your own Realm
    function createRealm(string calldata _name) external payable {
        require(!hasRealm[msg.sender], "You already have a realm");
        require(msg.value >= REALM_PRICE, "Insufficient ETH");
        require(bytes(_name).length > 0 && bytes(_name).length <= 32, "Invalid name length");

        hasRealm[msg.sender] = true;
        realms[msg.sender] = Realm({
            name: _name,
            farmLevel: 1,
            towerLevel: 1,
            academyLevel: 1,
            wallLevel: 1,
            lastClaim: block.timestamp,
            resources: 100,
            wins: 0,
            losses: 0
        });

        leaderboard.push(msg.sender);

        emit RealmCreated(msg.sender, _name);
    }

    /// @notice Claim accumulated resources
    function claimResources() external {
        require(hasRealm[msg.sender], "You don't have a realm");
        Realm storage myRealm = realms[msg.sender];

        uint256 timePassed = block.timestamp - myRealm.lastClaim;
        uint256 production = uint256(myRealm.farmLevel) * 8; // 8 resources per hour per level

        uint256 earned = (timePassed * production) / 3600;
        myRealm.resources += earned;
        myRealm.lastClaim = block.timestamp;

        emit ResourcesClaimed(msg.sender, earned);
    }

    /// @notice Upgrade buildings
    function upgradeBuilding(uint8 _building) external {
        require(hasRealm[msg.sender], "No realm");
        Realm storage myRealm = realms[msg.sender];
        require(myRealm.resources >= getUpgradeCost(_building), "Not enough resources");

        myRealm.resources -= getUpgradeCost(_building);

        if (_building == 1) myRealm.farmLevel++;
        else if (_building == 2) myRealm.towerLevel++;
        else if (_building == 3) myRealm.academyLevel++;
        else if (_building == 4) myRealm.wallLevel++;

        emit BuildingUpgraded(msg.sender, getBuildingName(_building), getBuildingLevel(msg.sender, _building));
    }

    /// @notice Attack another player's realm
    function attack(address _target) external {
        require(hasRealm[msg.sender], "You have no realm");
        require(hasRealm[_target], "Target has no realm");
        require(msg.sender != _target, "Cannot attack yourself");

        Realm storage attacker = realms[msg.sender];
        Realm storage defender = realms[_target];

        claimResources(); // Auto claim before attack

        uint256 attackPower = uint256(attacker.towerLevel) * 10 + uint256(attacker.academyLevel) * 5;
        uint256 defensePower = uint256(defender.wallLevel) * 12 + uint256(defender.academyLevel) * 8;

        bool won = attackPower > defensePower;

        if (won) {
            uint256 stolen = defender.resources / 4;
            attacker.resources += stolen;
            defender.resources -= stolen;
            attacker.wins++;
            defender.losses++;
        } else {
            attacker.losses++;
            defender.wins++;
        }

        emit AttackResult(msg.sender, _target, won, won ? defender.resources / 4 : 0);
    }

    function getUpgradeCost(uint8 _building) public pure returns (uint256) {
        if (_building == 1) return 80;
        if (_building == 2) return 120;
        if (_building == 3) return 100;
        if (_building == 4) return 90;
        return 999999;
    }

    function getBuildingName(uint8 _building) internal pure returns (string memory) {
        if (_building == 1) return "Farm";
        if (_building == 2) return "Tower";
        if (_building == 3) return "Academy";
        if (_building == 4) return "Wall";
        return "Unknown";
    }

    function getBuildingLevel(address player, uint8 _building) public view returns (uint16) {
        Realm memory r = realms[player];
        if (_building == 1) return r.farmLevel;
        if (_building == 2) return r.towerLevel;
        if (_building == 3) return r.academyLevel;
        if (_building == 4) return r.wallLevel;
        return 0;
    }

    /// @notice Get player's full realm info
    function getMyRealm() external view returns (Realm memory) {
        require(hasRealm[msg.sender], "No realm");
        return realms[msg.sender];
    }

    /// @notice Simple leaderboard (top 10 by wins)
    function getTopPlayers(uint8 _count) external view returns (address[] memory) {
        return leaderboard;
    }

    function withdraw() external onlyOwner {
        (bool success, ) = payable(owner()).call{value: address(this).balance}("");
        require(success, "Withdraw failed");
    }
}
