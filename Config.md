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
    # NONE, TITLE, ACTIONBAR, BOSSBAR, RAINBOW, COUNTER, SLOTS, RANDOM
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
  mythic:
    name: '&b&lMythic Pouch'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/34a3cb3899486ed5f70858afeac3c9d10ee9c0f2c18ea78092f2ba029744b85c
    glow: true
    animation: COUNTER
    min: 2000
    max: 2500
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &a$2000 &7- &a$2500'
  epic:
    name: '&c&lEpic Pouch'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/a3826181ce9012b665865f3ac0066307b4d02da281540104e0461ffefa7459fd
    glow: true
    animation: SLOTS
    min: 2500
    max: 3000
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &a$2500 &7- &a$3000'
  crazy:
    name: '&#FF0000&lC&#FF4000&lr&#FF7F00&la&#FFBF00&lz&#FFFF00&ly&#80FF00&l &#00FF00&lP&#008080&lo&#0000FF&lu&#4A00E9&lc&#9400D3&lh'
    material: PLAYER_HEAD
    head_data: http://textures.minecraft.net/texture/abf9c2b989f3d3ea1f88a39c6774a0b295ddaef4794cd3fe17b971937f2a4c6
    glow: true
    animation: RAINBOW
    min: 3000
    max: 3500
    currency: VAULT
    lore:
      - ''
      - '&7Open this Pouch to receive Money!'
      - ''
      - '&7Range: &a$3000 &7- &a$3500'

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

  # Slots Animation Settings
  slots:

    # How fast should the digits spin? (In ticks, 20 ticks = 1 Second)
    ticks: 2

    # How many spins should pass before the next digit locks in?
    lock_frames: 3

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 5

    # What sound should be played while spinning? (Empty for no sound)
    spin_sound: UI_BUTTON_CLICK

    # What sound should be played when a digit locks in? (Empty for no sound)
    lock_sound: ENTITY_EXPERIENCE_ORB_PICKUP

    # What sound should be played when the animation ends? (Empty for no sound)
    end_sound: ENTITY_PLAYER_LEVELUP

    # Should the Slot Machine Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color code that the Prefix will be displayed with
    prefix_color: '&6'

    # The color code that the Suffix will be displayed with
    suffix_color: '&6'

    # The color code that the spinning Digits will be displayed with
    spin_color: '&7'

    # The color code that the locked Digits will be displayed with
    lock_color: '&a&l'

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # The Title Message
    title: '&e✦ &6&lYour reward &e✦'

    # The Subtitle Message
    subtitle: '%reward%'

  # Counter Animation Settings
  counter:

    # How fast should the amount count up? (In ticks, 20 ticks = 1 Second)
    ticks: 2

    # In how many steps should the amount count up? (More steps = longer animation)
    steps: 24

    # How many times should the final amount flash?
    flashes: 8

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 5

    # What sound should be played while counting? (Empty for no sound)
    tick_sound: BLOCK_NOTE_BLOCK_HAT

    # What sound should be played when the animation ends? (Empty for no sound)
    end_sound: ENTITY_PLAYER_LEVELUP

    # Should the Count Up Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color code that the Amount will be displayed with while counting
    count_color: '&e'

    # The first color code that the final Amount will flash with
    flash_color_one: '&6&l'

    # The second color code that the final Amount will flash with
    flash_color_two: '&f&l'

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # The Title Message while counting
    count_title: '&7Rolling your prize...'

    # The Subtitle Message while counting
    count_subtitle: '%reward%'

    # The Title Message when the final Amount flashes
    win_title: '&a&lYOU WON'

    # The Subtitle Message when the final Amount flashes
    win_subtitle: '%reward%'

  # Rainbow Wave Animation Settings
  rainbow:

    # How fast should the wave move? (In ticks, 20 ticks = 1 Second)
    ticks: 2

    # How many frames should the animation last?
    frames: 30

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 5

    # What sound should be played while the wave moves? (Empty for no sound)
    wave_sound: BLOCK_NOTE_BLOCK_CHIME

    # What sound should be played when the animation ends? (Empty for no sound)
    end_sound: ENTITY_FIREWORK_ROCKET_TWINKLE

    # Should the Rainbow Wave Animation also send the Prize Message to the player?
    show_prize_message: false

    # The color codes of the wave, separated by commas
    colors: '&c,&6,&e,&a,&b,&9,&d'

    # The color code that the Amount will settle on when the wave ends
    final_color: '&6&l'

    # The color code of the filled part of the Progress Bar
    bar_filled_color: '&a'

    # The color code of the empty part of the Progress Bar
    bar_empty_color: '&8'

    # The symbol that the Progress Bar is made of
    bar_symbol: ▌

    # How many symbols should the Progress Bar have?
    bar_length: 20

    # Should the amount be formatted? (ie: 1,523,640)
    format: true

    # The Title Message when the wave ends
    end_title: '%reward%'

    # The Subtitle Message when the wave ends
    end_subtitle: '&a✔ &7Reward claimed'

  # Random Animation Settings
  random:

    # How long would you like players to be able to redeem Pouches with this Animation? (In seconds)
    cooldown: 6

    # Should the bossbar Animation also send the Prize Message to the player?
    show_prize_message: true

```