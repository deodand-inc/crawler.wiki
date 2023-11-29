Actors in the world, both PCs and NPCs, need to be able to navigate the game space in a way that accords to their knowledge of that space. If you don't know what lies beyond the circle of your torchlight, you should be able to speculatively move into spaces yet unseen (and bear the consequences of doing so).

How would we do this, technically? Well, essentially every entity needs to have their own navigation mesh. A navigation mesh is an object that describes the navigability of each point in a space. 

[Here](https://www.reddit.com/r/godot/comments/jx0vv8/best_way_to_implement_2d_grid_based_pathfinding/gctk3hu/) is a Reddit comment that lays out a simple algorithm for building a navigation mesh from a grid map. This uses [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html), which uses the famous [A*](https://en.wikipedia.org/wiki/A*_search_algorithm) pathfinding algorithm. But there is an even better fit (IMO) for us: [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html). 

There's a tutorial [here](https://www.youtube.com/watch?v=QRr_P_uqz8w) that gives an overview of this but I think the [sample code](https://github.com/theshaggydev/the-shaggy-dev-projects/blob/a33524d13defd59ca8404af977dcfd95f2c156a3/projects/godot-4/astargrid2d/src/sample_scene.gd) is even more illuminating.

In essence, each entity would have its own `AStarGrid2D` node that represents its knowledge of the space it's navigating. The size of this grid would always be equal to the maximum size of the zone. But whether each point is solid (read: passable) would be determined by the light radius of the entity.

So initially, their A* grid would just contain information about the tiles that they've seen. When the time comes for an entity to move towards a desired point, we'd move them step by step, and if the tile they're moving to is not one they already know about, we'd query the parent `TileMap` to see whether there is an obstacle there and update their A* grid at the end of their turn. If there is an obstacle there, then there turn would be cut short, and they'd have to create a new path to their destination on their next turn.

Here is this idea in pseudocode:

```python
def my_turn():
  # Imagine this function returns the desired position for this entity
  # based on AI goals
  target = get_target()
  # Get the path to the desired location - an array of Vector2s
  path = astar.get_point_path(tilemap.to_global(target))
  for (v2 in path):
    # If the node here is solid then mark it as such on our
    # A* grid and stop moving
    if (tilemap.node_at_point(v2).is_collidable):
      astar.set_point_solid(v2, true)
      break;
    # Otherwise, move this entity to the next position and 
    # continue iterating
    this.position = tilemap.to_local(v2)

  # We're now at our target position; add extra information to
  # the A* grid based on what's visible from this position
  this.compute_solidity_from_light()
```

In practice, it probably makes more sense to share A* grid between teams or factions of entities: for instance, the PC party probably all shares a single grid, and so too would a group of goblins in a dungeon, plus any creatures they are allied with. This would be computationally less expensive since only a handful of maps would need to be updated during any given turn. However, we could also try grid-per-entity and see how it goes!