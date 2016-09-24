Welcome to the PyCraft wiki!

# Dependency:
```
main.py
  -> network/server.py
    -> (network/interface.py)
      -> service/whole/handler/core.py
        -> service/whole/handler/entrance.py
        -> service/whole/handler/listener.py

service/whole/handler/entrance.py
  -> service/whole/world/core.py
    -> service/whole/world/*
      -> service/whole/handler/listener.py
      -> service/composite/*
        -> service/part/*
          -> service/primitive/*
```

# Processes:
```
main.py
network/portscanner.py
service/composite/chunk/factory.py
service/ai/process.py
```

# PyCraft/src directory:
```
pycraft
  client : Client tools for debugging.
  common
    buffer.py : Endian, ByteBuffer
    immutable.py : ImmutableMeta (meta class to realize the immutable object)
    log.py : Logger
    module.py : Utility for Python modules
    pqueue.py : PriorityQueue
    util.py
  console
    core.py : Console (command prompt)
  extension
    scratch : https://github.com/pilliq/scratchpy
      scratchpy3.py
  network
    packet
      apply.py : high level layer packets
      base.py : Packet (base class of packet), ApplicationPacket (base class of high level layer packets), StreamRaw (unclassified packet)
      ctrl.py : low level layer packets to control
      data.py : low level layer packets to carry data
      ids.py : ID (packet identifiers)
    container.py : DataPacketContainer, SplitPacketContainer (temporarily hold packets)
    interface.py : Reliability, Session, Handler (request interface that the server will refer)
    logger.py : LogName, server, packet (logger objects)
    portscanner.py : PortScanner (port scan process)
    protocol.py : Protocol (aggregating packets. 'net' object is low level layer. 'app' object is high level layer.)
    scheduler.py : Scheduler (manage timeout)
    server.py : Server (handle packets), Session (handle packets on a per-player client)
    window.py : WindowIndex, DataPacketWindow, EncapsulatedPacketWindow (window control)
  service : It depends only on 'network/server.py'.
    ai
      base.py : MobAI (base class of mob AI)
      process.py : MobAIProcess 
      scratch.py : ScratchAgent, ScratchAgentManager
      values.py : MobStatus, MobMotion (input and output of MobAIProcess)
    clock
      normal.py : Clock
      static.py : StaticClock (for debug)
    composite
      chunk
        core.py : Chunk
        factory.py : ChunkFactoryProcess, ChunkFactory
        tran.py : ChunkTransaction
      container
        base.py : Container, PlacedContainer (base class of container)
        placed.py : ChestContainer, FurnaceContainer (placed container)
        player.py : InventoryContainer, ArmorContainer
      entity
        animal.py : Animal entities
        base.py : Entity, LivingEntity, MobEntity (base class of entity)
        item.py : ItemEntity
        monster.py : MonsterEntity (base class of monster entity) and moster entities
        player.py : PlayerEntity
      populator
        register.py : Populator registry
        tree.py : TreePopulator
      structure
        base.py : Structure
        tree.py : Tree
    lang
      base.py : Language
      ja.py : for Japanese
    part
      accident
        base.py : Accident (base class of accident)
        defs.py : Concrete class of accident (Fall, AttackByPlayer, etc.)
      biome
        base.py : Biome (base class of biome)
        defs.py : Concrete class of biome (GrassyBiome, SandyBiome, etc.)
        ids.py : Biome identifiers
        instance.py : BiomePool (instance pool)
        selector.py : BiomeSelector
      block
        base.py : Block (base class of block)
        const.py : SaplingType
        defs.py : Concrete class of block (Air, Stone, etc.)
        factory.py : BlockFactory
        ids.py : Block identifiers
      item
        armor.py : Armor
        base.py : Item, BlockItem, BreakableItem (base class of item)
        factory.py : ItemFactory
        ids.py : Item identifiers
        recipe.py : FurnaceRecipe
        things.py : Sign, Door, etc.
        tool.py : Tool, Hoe, Pickaxe, etc.
      tile
        base.py : BlockEntity, ContainerEntity
        defs.py : Chest, Furnace, Sign
      recipe.py : Recipe data to use in packet
    primitive
      fuzzy
      geometry
      values
    whole
      handler
        packet
          base.py : Packet (base class of high level layer packets)
          both.py : packets to be send and receive
          buffer.py : ByteBuffer (byte buffer for high level layer packets)
          ids.py : packet identifiers
          recv.py : packets to be receive
          send.py : packets to be send
        core.py : packet handler that called network/server.py
        entrance.py : WorldEntrance (it refer world. it has event queue)
        listener.py : WorldEventListener (it is refered by world. it has event queue)
        player.py : Player, ChunkMonitor (chunks that player cache)
        protocol.py : Protocol (aggregating packets)
        queue.py : EventQueue
        task.py : TaskID
      store
        dao.py : Data Access Objects
        facade.py : Facade of DAO
      world
        core.py : World
        entity.py : EntityWorld (entity part of World)
        law.py : MotionLaw
        light.py : BlockCursor, BlockLight, 
        map.py : ChunkInfo, GroupByScore, ChunkMap
        mob.py : MobWorld (mob part of World)
        player.py : PlayerWorld (player part of World)
        terrain.py : Terrain (terrain part of World)
        tile.py : BlockEntityWorld (block entity part of World)
    config.py : Config
    const.py : GameMode, Difficulty, ContainerWindowID, EntityType, EntityEventID, LevelEventID, PlayerActionID
    logger.py : server (logger objects)
  main.py
```

# Links

- http://www.minecraftinformation.com/