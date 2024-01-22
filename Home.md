# Overview:
Influence Claims is a custom claims plugin that protects land based on use. By building, crafting, brewing, enchanting, or smelting inside a chunk, you can generate Influence for your city, which provides protection from outside forces in that chunk. Simply create a city and start playing to begin generating Influence!
# Getting Started:
- To create a city, use the command /CityCreate [City Name]. Your city name can be as long as you choose and may contain spaces, but keep in mind that you or other players may need to refer to your city by name when using certain commands.
- To invite players to your city, use /CityInvite [Username]
- To join a city, use the command /CityAccept to generate a clickable list of your city invites, or use /CityAccept [name] to accept an invite from a specific city.
- To begin generating Influence and protecting your land, simply start playing! More information on Influence will be provided in the section below.
# Influence:
The amount of Influence your city has in a chunk determines the level of protection that chunk will receive. Influence is gained by playing Minecraft as you normally would: building, crafting, brewing, enchanting, and smelting all provide Influence! There are two types of Influence: **Temporary** and **Permanent**.
- Temporary Influence is earned by placing blocks, crafting, brewing, enchanting, or smelting inside a chunk. Temporary Influence provides a buffer that protects your chunks, and puts Pressure on neighboring chunks but is depleted more quickly than Permanent Influence.
- Permanent Influence can only be earned by placing blocks inside a chunk. Whenever Permanent Influence is earned, an equal amount of Temporary Influence will also be earned. Permanent Influence is more difficult to lose, and will slowly be depleted only when the city runs out of Temporary Influence.
- More valuable blocks and items provide more Influence, so placing a diamond block will provide more Influence than placing a dirt block, and crafting diamond tools will provide more influence than crafting wooden tools. The value of blocks and items is configurable.
- Chunks must meet the minimum claim threshold for partial protection and meet the maximum claim threshold for full protection. Partial protection randomly stops Total Claims / Maximum Claim percentage of the time. Minimum and maximum claim thresholds are configurable.
- The amount of Influence present in a given chunk can be seen by standing in that chunk and using the command "/CityChunk".