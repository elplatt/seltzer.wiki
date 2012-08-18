The seltzer code is organized into several layers of abstraction.  From top to bottom, the layers are:

1. [[Theme Layer]] (HTML generation)
2. [[Structure Layer]] ([[Tables]], [[Forms]], etc.)
3. [[Data Layer]] (Database communication)

The Theme layer produces themed HTML from the structure layer.  Functions in this layer start with the "theme_" prefix and take Structure layer objects as input.

The Structure layer produces tree data structures that represent display elements (tables, forms, etc.)  These functions end with the "_table" or "_form" suffix.  These functions usually take Data layer objects as input.

The Data layer produces tree data structures that represent abstract entities (contacts, users, etc.)  These functions end in the "_data" suffix and communicate with the database via SQL.