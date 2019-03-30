All of the internals for the LearnASM language are located in /src/js/lang/LearnASM.js. The reason this part is separate from the rest of the code is this allows me to implement additional languages in the future. Currently, there is no user-interface support for this, but by changing an import, one could switch out the language and adapt the LearnASM UI to work with any assembly language, or even higher-level languages if you include a compiler.

# The usage of `is_safe`
The function is_safe is a function present in my code that allows the program to determine if a value is not null or undefined. I could just use `if (myint)`, but this would evaluate to `false` when the value is `0`. I may have overused it though.

# Assembler
The assembler is responsible for assembling the instructions that the user writes into bytecode. This is returned as an array of integers, each representing a single byte. I could replace this with a Uint8Array, but I leave areas where there is no code `undefined`, so the simulator could detect if the user loads `undefined` data to aid program debugging. This debug warning is not yet implemented.

**Note:** Throughout this explanation, I will go into detail, but I may not mention every little function. If you're interested, I recommend that you open the code in another tab.

The assembler is called inside `src/js/core.js` and is called in two parts:
## Call to `interpret`
The first time `core` calls the assembler, it calls the `interpret` function. The interpret function takes the text list of instructions and converts them into objects that represent each line. The reason I had the core itself call this stage is because if I added a block dragging interface, the block UI would write directly to these objects and could bypass the `interpret` stage entirely. In other words, the `interpret` stage serves entirely to convert text into object.

This function will iterate through each line and parse it. It will then call either `translate_directive`, `translate_label`, or `translate_instruction`, depending upon which type it detects.

### `translate_directive`
This simply finds the name of the directive in the `directive_funcs` lookup table and calls the function associated with it.
### `translate_label`
This adds the label to a map of label name to the location where it can be found in memory. This uses the `real_loc` variable, which stores the location of the next instruction in memory so that branch and load instructions can find it.
### `translate_instruction`
This function starts by building a list of opcode arguments. They are split by `,` and trimmed. This calls the `ins_txt_to_obj` function. 

The `ins_txt_to_obj` function first determines the opcode, flags, and condition codes. It sets these in the instruction object that it is building. It then checks the list of psuedoinstructions built into the language. If it finds the instruction there, it calls the pseudocode function, which takes over where `ins_txt_to_obj` left off, possibly overwriting it's flags and condition codes, or duplicating the instruction to create more than one instruction. Otherwise, it will fill in the remaining fields.

The `translate_instruction` will continue by adding extra metadata to the instruction object, such as line number (`.line`) and the address in memory (`real_addr`). If it encounters an instruction, it will continue by allocating four bytes in memory for it. If it's a raw (binary) value, it will allocate only one.

## Call to `assemble`
Now, most of the hard work is already done. This function first goes through each object and finds any that reference a label. These labels are temporarily stored by their name. It uses the label lookup table to determine the actual value used by this object and stores it in src1 or directly in the raw value, depending upon if it's an instruction or raw value. These are then converted into binary (using the `instruction_to_bytecode` function for instructions) and added to the `image_map` object, including line number information to aid debugging. The function finishes by adding the reset vectors if it cannot find them.

# The CPU
## The Memory Manager
While this is not actually a component of the language file itself, it is important, so I'm going to talk about it here. The memory manager allows the CPU to access the memory, but also models things like read-only memory, RAM, and memory-mapped I/O. The `alloc_block` function allows the CPU to allocate memory in its preferred memory map. Its arguments are the callbacks used, the block start, the block end, and the data passed into the callbacks. The callback functions depend on the type of memory and determine its behavior (see `/src/js/core.js`). In addition, it has `read8`, `read16`, `read32`, `write8`, `write16`, and `write32` functions for reading and writing to memory based on the memory map. It also has `readline8`, `readline16`, and `readline32` functions for finding the line number of the user's code that created a particular instruction.

## The CPU (again)
The CPU is the segment of code responsible for actually running the program. The `cycle` function is called by the core and this causes the CPU to step forward. The CPU code is much more self-explanatory than the assembler code. The CPU starts by fetching the next instruction. It evaluates the condition codes to see if the instruction should execute in the first place. Next, it calculates the values for each of the sources. Finally, it reads the opcode, calls the associated function, and stores the values in the destination.

**Note:** As I have been writing this, I have located legacy code that is "dead" and will never actually run. If you find any, please submit an issue!