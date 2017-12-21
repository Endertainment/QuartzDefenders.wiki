Each game have own section in `games.yml`. Edit this sample configuration for own purpose.
```YAML
### games.yml ###
Games:
  QD_1: #game ID
    game_name: qd_1 #game name, must by unique
    world_name: QuartzDefenders #name of folder with world (QuartzDefenders/maps)
    map_name: '&l&cQuartz &bDefenders' #map name for players
    map_center: #map center, used in calculation of boundaries
      x: 0
      y: 64
      z: 0

    ###Balance type
    #Valid types:
    #NO_BALANCE
    #DEFAULT_BALANCE 
    #TEAM_KD_BALANCE

    balance_type: DEFAULT_BALANCE
    difficulty: HARD #vanilla difficulty of world
    autostart: false #autostart if enough players
    min_players: 1 #minimum players count to start game
    players_in_team: 7 #maximum players in one team
    respawn_time: 10 #respawn time in seconds
    quartz_health: 75 #start quartz health
    kill_stats: true #include kills to stats
    
    ###Teams list, valid team names:
    #RED
    #BLUE
    #GREEN
    #YELLOW
    #MAGENTA
    #AQUA
    #GRAY
    #PINK
    #WHITE
    #BLACK

    teams:
    - RED
    - BLUE
    locations: #teams locations
      RED:
        spawn:
          x: 100
          y: 100
          z: 100
          yaw: 135
          pitch: 0
        quartz:
          x: 84
          y: 91
          z: 84
        shop:
          x: 84
          y: 64
          z: 84
      BLUE:
        spawn:
          x: -100
          y: 100
          z: -100
          yaw: -45
          pitch: 0
        quartz:
          x: -84
          y: 91
          z: -84
        shop:
          x: -84
          y: 64
          z: -84
    map_spawn: #spawn for spectators and players before game starts
      x: 0
      y: 100
      z: 0
    spectator_room: true #generate glass room for players before game start? 20x20x5 with center at map spawn
    build:
      height: 100 #max build height
      radius: 150 #max build radius
    diamond_defenders: false #spawn wither-skeletons on regenerative diamond ore break?
    alchemists: #skeletons that drops alchemists money
      radius: 10 #radius from location to check players and spawn skeletons
      list: #use [] to disable
      - 32,62,-35
      - -35,62,32
    regenerative_blocks: #Use ingame command for convenient editing
      DIAMOND_ORE:
        regenerate_time: 500
        list:
        - 0,100,0
      
```