# Multiclassing
## What is multiclassing
Multiclassing is a rpg mechanic where a player can enter multiple classes. For example, a player could multiclass between a knight and an elementalist to become a character who combines physical and magical attacks.
## Key Feature
* provide framework for game designers to combine two classes
## Implementation
* multiclassing works by combining two classes to create one new multiclass.
 * The base stats of the original class will be kept.
 * The attributes, effects, and abilities of both classes will be combined.
 * The new class will have access to both classes skilltrees, or two the corresponding sections of the main skill tree (see below).
* only two classes can be combined with one function call, but, with repeated function calls, any number of classes can be combined.
## Critical TODO
* Finish direct implementation of the multiclass function within the class module.
   * Combine the attributes of both class.
     * Something for this is implemented, but I don't know if it works. It is also not a deepcopy.
   * Combine the effects for the classes.
     * This will likely require creating a get_all function for effects_hash_t.
   * Combine combat and noncombat skill from both classes
     * Similarly, this will likely require a get_all function from hash tables.
   * Combine the skill trees of the two classes.
     * This can likely be done by implementing an 'empty' base node to connect the trees.
* Update outside implementation
   * Currently, all implementation of the class function will work with multiclassing. Future additions (like an update to skill prereqs currently being considered by the skill tree group) may change this. These mainly preclude to checking a classes name directly.
## Less important TODO
* Currently, component classes are held in a list, and an ht would work better.
* Catch potential overflow in short and long description concatenation (of multiclasses with 6+ components);
* Format shortdescs to have the word and in them, for proper grammar.
* In case class_new fails, free memory allocated for subclass.