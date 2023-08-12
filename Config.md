```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                           LuckyPouches                                       |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# Plugin Settings
settings:

  # Would you like to check for Updates on startup?
  check_for_updates: true

  # How often should LuckyPouches clear invalid player cache? (In seconds)
  cache_interval: 120

# Pouch List
pouches:
  common:

    # The display name of the Pouch
    name: '&6&lCommon Pouch'

    # The material of the Pouch, Make sure the material exists on your Spigot Version
    material: PLAYER_HEAD

    # Would you like the Pouch to be a Head with a texture?
    # Set the material to 'PLAYER_HEAD' then visit https://minecraft-heads.com/custom-heads
    # Grab either the minecraft texture URL, or the Hash and Enter it here!
    head_data: http://textures.minecraft.net/texture/d5c6dc2bbf51c36cfc7714585a6a5683ef2b14d47d8ff714654a893f5da622

    # Would you like this Pouch to Glow?
    glow: true

    # Current Animations
    # NONE, TITLE, ACTIONBAR, BOSSBAR, RANDOM
    animation: NONE

    # The Minimum amount of money a Player can receive
    min: 100

    # The Maximum amount of money a Player can receive
    max: 500

    # Current Currencies
    # VAULT, XP, ELITEMOBS
    currency: VAULT

    # The Pouch's Lore
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &6$100 &7- &6$500'
  uncommon:
    name: '&e&lUncommon Pouch'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/f37cae5c51eb1558ea828f58e0dff8e6b7b0b1a183d737eecf714661761
    glow: true
    animation: ACTIONBAR
    min: 500
    max: 1000
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &e$500 &7- &e$1000'
  rare:
    name: '&3&lRare Pouch'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/25807cc4c3b6958aea6156e84518d91a49c5f32971e6eb269a23a25a27145
    glow: true
    animation: BOSSBAR
    min: 1000
    max: 1500
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &3$1000 &7- &3$1500'
  legendary:
    name: '&a&lLegendary Pouch'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/f3d5e43de5d4177c4baf2f44161554473a3b0be5430998b5fcd826af943afe3
    glow: true
    animation: TITLE
    min: 1500
    max: 2000
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &a$1500 &7- &a$2000'

# Currency Settings
currencies:
  vault:
    prefix: $
    suffix: ''
  xp:
    prefix: ''
    suffix: XP

# Animation Settings
animations:

  # None Animation Settings
  none:

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 0

    # Should this animation also send the Prize Message to the player?
    show_prize_message: true

    # What sound should be played? (Empty for no sound)
    sound: ''

  # Title Animation Settings
  title:

    # How fast should the title progress be? (In ticks, 20 ticks = 1 Second)
    ticks: 10

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 3

    # What sound should be played? (Empty for no sound)
    start_sound: ''

    # What sound should be played? (Empty for no sound)
    end_sound: ''

    # Should the title Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color code that the Prefix will be displayed with
    prefix_color: '&a'

    # The color code that the Suffix will be displayed with
    suffix_color: '&a'

    # The color code that the Amount will be displayed with
    reveal_color: '&a'

    # The color code that the Obfuscated Digits will be displayed with
    obfuscate_color: '&b'

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # Should the comma be shown?
    reveal_comma: false

    # Should the Amount start getting shown Right to Left?
    right_to_left: true

    # The Title Message
    title: '%reward%'

    # The Subtitle Message
    subtitle: '&fOpening Pouch...'

  # Actionbar Animation Settings
  actionbar:

    # How fast should the actionbar progress be? (In ticks, 20 ticks = 1 Second)
    ticks: 10

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 3

    # What sound should be played? (Empty for no sound)
    start_sound: ''

    # What sound should be played? (Empty for no sound)
    end_sound: ''

    # Should the actionbar Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color code that the Prefix will be displayed with
    prefix_color: '&a'

    # The color code that the Suffix will be displayed with
    suffix_color: '&a'

    # The color code that the Amount will be displayed with
    reveal_color: '&a'

    # The color code that the Obfuscated Digits will be displayed with
    obfuscate_color: '&b'

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # Should the comma be shown?
    reveal_comma: false

    # Should the Amount start getting shown Right to Left?
    right_to_left: true

    # The Actionbar Message
    actionbar: '&fYou have earned %reward%'

  # BossBar Animation Settings
  bossbar:

    # How fast should the bossbar progress be? (In ticks, 20 ticks = 1 Second)
    ticks: 10

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 6

    # What sound should be played? (Empty for no sound)
    start_sound: ''

    # What sound should be played? (Empty for no sound)
    end_sound: ''

    # Should the bossbar Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color code that the Prefix will be displayed with
    prefix_color: '&a'

    # The color code that the Suffix will be displayed with
    suffix_color: '&a'

    # The color code that the Amount will be displayed with
    reveal_color: '&a'

    # The color code that the Obfuscated Digits will be displayed with
    obfuscate_color: '&b'

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # Should the comma be shown?
    reveal_comma: false

    # Should the Amount start getting shown Right to Left?
    right_to_left: true

    # The BossBar Message
    text: '&fYour prize is %reward%'

  # Random Animation Settings
  random:

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 6

    # Should the bossbar Animation also send the Prize Message to the player?
    show_prize_message: true
```