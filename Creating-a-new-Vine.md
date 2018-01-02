Vines can be considered a more advanced form of Bushes. They are larger multiblock structures that spawn bushes along their length. As such they consist of three parts, a seed and bush part identical to those listed in the [[Creating a new Bush]] page. The only distinction is that the `prefab` field of the seed should point to a prefab with a  [`VineDefinitionComponent`](Components#vine-definition).

## Vines

The vine section comprises of a [`VineDefinitionComponent`](Components#vine-definition). This component contains the block to use as the trunk as well as the time it takes for the vine to grow. The `bud` field should contain a prefab containing the [`BushDefinitionComponent`](Components#bush-definition) to use for the buds.  
For example, here is the `AdditionalFruits:Passionfruit` vine prefab.  
![Image](https://i.imgur.com/7yb7yhy.png)
