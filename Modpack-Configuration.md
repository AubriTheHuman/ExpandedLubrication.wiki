# Welcome to the ExpandedLubrication wiki!

This mod requires Immersive Engineering and Immersive Petroleum to run. Future support is coming for Immersive Geology and Immersive Industry.

ExpandedLubrication can pretty much be entirely configured, including disabling support for any machine (WIP)

## Defining Lubricant fluids based on tier

Lubricants can be defined across 4 tiers. Each one will automatically register to Immersive Petroleum as a lubricant.
New lubricants can be defined in a datapack at `data/minecraft/tags/fluids/lubetierX.json` where X is the desired tier.
To not have any lubricants in a tier, just leave the values empty and override the default, which I recommend you do anyway.
` 
> {
>   "replace": false,
>   "values": [
>     "immersivepetroleum:oil"
>   ]
> }
`

## Configuring Lubricant effects

The config `expandedlubrication-common.toml` defines the strength of each tier, you can define the number of bonus actions each tick a lubricant supplies. Using a value greater than one will cause at least one bonus tick per tick, at least doubling the speed.
Can be defined as such:
`
> #Number of extra ticks tier 1 lubricants do. Default: 0.25 (1.25x speed)
> "Tier 1 factor" = 0.25
`

The speed of consumption can also be configured per tier. It must be an integer value and is the amount consumed every 4 ticks:
`
> #Consumption speed of tier 1 lubricants, calculated as n per every 4 ticks. Default: 1 (5/s)
> "Tier 1 Consumption" = 1
`


