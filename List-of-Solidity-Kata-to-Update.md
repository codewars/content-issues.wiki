The following kata need some updates to enable Solidity 0.8.16.

Note that `web3` package is no longer used and not installed.  
See <https://hardhat.org/tutorial/testing-contracts> for how to write tests.

<details>
<summary>Click to see a basic test example</summary>

```javascript
const { loadFixture } = require("@nomicfoundation/hardhat-network-helpers");
const { assert } = require("chai");

describe('GiftCoin', function() {
  async function deployFixture() {
    const accounts = await ethers.getSigners();
    const Contract = await ethers.getContractFactory("GiftCoin");
    const contract = await Contract.deploy();
    await contract.deployed();
    return { accounts, contract }; 
  } 

  it("should start an account with 0 coins", async function() {
    const { accounts, contract } = await loadFixture(deployFixture);
    const balance = await contract.balanceOf(accounts[0].address);
    assert.equal(balance, 0, "addresses should initially have zero coins");
  });
});
```

</details>

1. [Beginner Series #2 Clock](https://www.codewars.com/kata/55f9bca8ecaa9eac7100004a/solidity)
1. [Century From Year](https://www.codewars.com/kata/5a3fe3dde1ce0e8ed6000097/solidity)
1. [Count by X](https://www.codewars.com/kata/5513795bd3fafb56c200049e/solidity)
1. [Expressions Matter ](https://www.codewars.com/kata/5ae62fcf252e66d44d00008e/solidity)
1. [Grasshopper - Check for factor](https://www.codewars.com/kata/55cbc3586671f6aa070000fb/solidity)
1. [Grasshopper - Summation](https://www.codewars.com/kata/55d24f55d7dd296eb9000030/solidity)
1. [Grasshopper - Terminal game move function](https://www.codewars.com/kata/563a631f7cbbc236cf0000c2/solidity)
1. [HelloWorld Smart Contract!](https://www.codewars.com/kata/5a62e568e626c512fd000007/solidity)
1. [Is n divisible by x and y?](https://www.codewars.com/kata/5545f109004975ea66000086/solidity)
1. [Maximum Multiple](https://www.codewars.com/kata/5aba780a6a176b029800041c/solidity)
1. [Roman Numerals Encoder](https://www.codewars.com/kata/51b62bf6a9c58071c600001b/solidity)
1. [Store Smart Contract!](https://www.codewars.com/kata/5a63ca6380eba8bb5600005a/solidity)
1. [String repeat](https://www.codewars.com/kata/57a0e5c372292dd76d000d7e/solidity)
1. [Sum of angles](https://www.codewars.com/kata/5a03b3f6a1c9040084001765/solidity)
1. [Sum of odd numbers](https://www.codewars.com/kata/55fd2d567d94ac3bc9000064/solidity)
1. [Third Angle of a Triangle](https://www.codewars.com/kata/5a023c426975981341000014/solidity)
1. [Tic-Tac-Toe Checker](https://www.codewars.com/kata/525caa5c1bf619d28c000335/solidity)