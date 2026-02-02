
hasMany, belongsTo, belongsToMany.

Sempre use eager loading:

Post::with('comments')->get();
