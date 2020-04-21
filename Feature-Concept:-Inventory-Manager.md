## General

Inventory Manager will be a new feature that encompasses all of the project, including the datase, API and commands.

### Goal

As a user, I want to:
* use the below features through Discord commands and a website
* register an inventory for my character
* have private access to my inventory
* add containers (e.g. Backpack, Sack, Pouch) to my inventory
* keep track of containers' weight capacity
* add standard (D&D 5E SRD) and custom items to containers or general inventory
* import items to my inventory from a DnDBeyond character (access json via url)
* [web only] drag & drop items to containers
* keep track of currency and weight
* [optional] handle non-coin currency (such as gems and art objects)

## Implementation

### Mongoose Model

Add a new model called "Inventory", with the following structure:

	Inventory
	 ∟ Containers
	    ∟ Default Container: for equipment not included in other containers
	    ∟ Other Containers: for Backpack, Pouch, Sack, etc.