# Safety and Ease of use
To ensure the safety of Data and Ease of use, the API will never give you a `bounty` object, which is used in the LuckyBounties plugin, but rather a representation called `BountyData` or `EcoBountyData`. These "Representations" hold all relevant information, and thus should be sufficient for use in the API. (This is done, so you can actually use the DATA, since "pure" bounty objects only hold their payment, nothing else)

**It is advised to not instantiate these objects. (You shouldn't have to)**

## BountyData
* `public ItemStack payment()`    The payment for killing the target
* `public UUID target()`          The target of the bounty
* `public UUID setter()`          The setter of the bounty

## EcoBountyData
* `public float payment()`
* `public UUID target()`