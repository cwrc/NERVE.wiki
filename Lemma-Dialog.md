### Current Features
* Left click on category to toggle view of category.
* Double left click on category to select only that category.
* Left click on "*" to select all categories.
* Left click on "X" to unselect all categories.
* Clicking on a lemma button will select all entities with that lemma.
* Multiple clicks on the same lemma button will cycle through all entities with that lemma.
* Selecting / Unselecting a category will cause all entities with that tag will show the background color.
* * Mouseover / Selecting an entity will cause the background color to show.
* Dragging a **source** entity to a **destination** entity will copy the source entity values to the destination (akin to copy-paste)_1_.
* Dragging a **source** entity to a **destination** lemma button will copy the destination lemma values to the source entity (akin to placing in a category)_1_.
* Dragging a **source** lemma button to a **destination** lemma button will copy the destination lemma values to the source lemma values (akin to placing in a category)_1_.
* Changing the **lemma or the tag** of an entity will cause a new lemma button to be created if that lemma-tag combination did not exist.
* Changing the **lemma or the tag** of an entity will cause a new lemma button to be remove if that lemma-tag combination no longer exists.

_1. Behaviour of drag is fairly simple to modify._

### Posible Features
* Shift click a lemma button will add all relevent entities to the currently selected entities.

### Known Bugs
* Changing the link of a member does not change the link in the lemma button.  Subsequent insertions into the button will not copy link values.
* Changing the tag value of an entity when that category is not selected causes a lemma button to appear.
