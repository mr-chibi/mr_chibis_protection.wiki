## Datapack File: claim_protection/data/protection/functions/timer/config.mcfunction

#### Alert Player of claims being added:
execute as @a at @s run tellraw @s [{"text": "[Claim Protection]: ", "color": "green"}, {"text": "Added 100 claims for playing a hour!"}]

# Change claims given per hour:
execute as @a at @s run scoreboard players add @s claim_int 100
