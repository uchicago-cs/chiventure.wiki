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
   * Combine the effects for the classes.
     * This will likely require creating a get_all function for effects_hash_t.
* Update documentation in README files.
* Create tests
## Less important TODO
* Currently, component classes are held in a list, and an ht would work better.
   * This may not actually be true, based on the current implementation in class_item_restriction.
* Catch potential overflow in short and long description concatenation (of multiclasses with 6+ components);
* Format shortdescs to have the word "and" in them, for proper grammar.
* In case class_new fails, free memory allocated for subclass.
* Add redundancy checks (if multiple classes can have the same skill or attribute).
## Potential TODO (things that aren't necessarily problematic, but could be).
* Make deepcopy of nodes in new tree and new skill inventories.
* Check for failure in functions that can fail (and return results).
* Combine the attributes of both class.
  * Something for this is implemented, but I don't know if it works. It is also not a deepcopy, which may or may not be relevant.
  * Because the attribute object is never actually used in chiventure code, the usability of the combination may depend on future implementation, and therefore be a task for the future.
## Continual TODO (things neccesary for maintenance)
* Ensure that outside implementation of class features properly accessing class data in a way compatible with multiclassing.