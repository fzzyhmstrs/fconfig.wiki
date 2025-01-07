As of 0.6.0, there is a robust Context Handling system built into Fzzy Config. This system
* Captures key inputs with a custom Keybind system
* Acts on inputs across "layered" context handling systems
* Opens actions in a right click menu where and when applicable

## The Foundation
The Context Action system, at its core, is a layered user-input handling technique. It was birthed from and inspired by techniques built into Minecraft itself:
* Keybinds
* Screen key and mouse input 
* Narration building

The vanilla keybind and screen input handling systems both have flaws that this context action system aims to address.
* Keybinds in vanilla overwrite each other if you double-map a keybind to the same key
* Keybinds can't have modifiers (Ctrl, Shift, Alt)
* To capture inputs on screens, you need to hardcode each interaction, properly ensuring execution order and so on. 
* Minecraft in general has no concept of context menus (right click menus)

### The `ContextType`
The first step in resolving these and other issues was unifying the input capture method. Why should screens not use keybinds just like... keybinds?

Enter `ContextType`. A ContextType is two things (unless it isn't, see below), an input listener and a `Map` key. The first is pretty self-explanatory. It accepts calls from a parent system and listens for relevant inputs. As a Map key, ContextType is used when building context menus for organization and ordering.

Any system can interact with ContextTypes in a unified manner. Be it keybind inputs from the keyboard, input codes from screen methods, or otherwise. Either mouse or keyboard input can be handled.

#### Example

## Under Construction 🏗️

### Now What?
Now that we have a universal input-capture system, what do we do with it? We handle the input of course! But before we get into that, we have to talk about layers *pause for Shrek onion joke*. The context type system can detect more than one relevant input for a given user input scenario. If the user pressed `Ctrl + Shift + Z`, we might have a `Ctrl + Shift + Z` and plain `Z` type returning as relevant. How do we layout a handling system that can take this into account while providing inputs everywhere that needs them? We take a layered, event-like approach that passes information back and forth between layers

| Layer         | Purpose                                       | Direction     |
|---------------|-----------------------------------------------|---------------|
| Game Engine   | Handling in-game keybinds                     | Downstream ⬇️ |
| Screen        | Screen-wide context                           |               |
| List          | List actions, page up/down etc.               |               |
| List Element  | Individual element actions, clear, copy, etc. |               |
| Element Child | specialized actions                           | Upstream ⬆️   |

### The `ContextHandler`
The `ContextHandler` interface is designed to do just that, handle a passed context type. Any piece of your interaction puzzle that needs to manage inputs should implement this interface. 

Handling a received context input starts at the "head" of the applicable game layers and proceeds **downstream**. For a screen input, that would be at the screen layer. If the screen has a valid need for the passed type, it should handle it and pass back execution there. If it doesn't, pass handling to its child(ren). Rinse and repeat.

You end up with a downstream cascade, passing handling down as needed or returning back on success

| Layer         | Not Handled             | Handled        |
|---------------|-------------------------|----------------|
| Screen        | Pass to List ⬇️         | Return true ↗️ |
| List          | Pass to List Element ⬇️ | Return true ↗️ |
| List Element  | Pass to Child ⬇️        | Return true ↗️ |
| Element Child | Return false ↗️         | Return true ↗️ |

## Under Construction 🏗️