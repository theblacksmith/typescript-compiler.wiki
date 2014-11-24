## Interfaces, Types and Enums

### `DiagnosticCategory` enum

> `0` **Warning** <br>
> `1` **Error** <br>
> `2` **Message**
    
### `ScriptTarget` enum

> `0` ES3 <br>
> `1` ES5

### `FileReference`

> `number` **pos** <br>
> `number` **end** <br>
> `string` **filename**    
    
#### `CompilerOptions`

> [DEPRECATED] `boolean` **fullTypeCheckMode** ` default: false `

> **Note:** TypeScript tsc compiler doesn't allow it to be changed so we shouldn't either

#### `Diagnostic`

> [[<code>SourceFile</code>|Interfaces#sourcefile-interface]] **file**<br>
> `number` **start**<br>
> `number` **length** <br>
> `string` **messageText** <br>
> [[<code>DiagnosticCategory</code>|Interfaces#diagnosticcategory-enum]] **category**<br>
> `number` **code** <br>

#### `Map<TValue>`

> `TValue` _some\_key_ <br>
> `TValue` _another\_key_ <br>
> `TValue` . . . 

&nbsp; &nbsp; Works just like an object where values are of type `TValue`

#### `NodeFlags` enum
> `0x0001` **Export** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Declarations_<br>
> `0x0002` **Ambient** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Declarations_ <br>
> `0x0004` **QuestionMark** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Parameter/Property/Method_ <br>
> `0x0008` **Rest** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Parameter_ <br>
> `0x0010` **Public** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Property/Method_ <br>
> `0x0020` **Private** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Property/Method_ <br>
> `0x0040` **Static** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Property/Method_ <br>
> `0x0080` **MultiLine** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Multi-line array or object literal_ <br>
> `0x0100` **Synthetic** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Synthetic node (for full fidelity)_ <br>
> `0x0200` **DeclarationFile** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _Node is a .d.ts file_ <br>
> `0x0073` **Modifier** = `Export | Ambient | Public | Private | Static` <br>

#### `Node`

> `number` **pos** <br>
> `number` **end** <br>
> [[<code>SyntaxKind</code>|]] **kind** <br>
> [[<code>NodeFlags</code>|Interfaces#nodeflags-enum]] **flags** <br>
> `number` **id?** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Unique id (used to look up NodeLinks)<br>
> [[<code>Node</code>|Interfaces#node]] **parent?** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Parent node (initialized by binding)<br>
> [[<code>Symbol</code>|]] **symbol?**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Symbol declared by node (initialized by binding)<br>
> [[<code>SymbolTable</code>|]] **locals?** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Locals associated with node (initialized by binding)<br>
> [[<code>Node</code>|Interfaces#node]] **nextContainer?** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Next container in declaration order (initialized by binding)<br>
> [[<code>Symbol</code>|]] **localSymbol?** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Local symbol declared by node (initialized by binding only for exported nodes)<br>
    
#### `SourceFile`

> `string` **filename** <br>
> `string` **text** <br>
> `string[]` **amdDependencies** <br>
> [[<code>FileReference</code>|Interfaces#filereference]][] **referencedFiles** <br>
> [[<code>Diagnostic[]</code>|Interfaces#diagnostic]] **syntacticErrors** <br>
> [[<code>Diagnostic[]</code>|Interfaces#diagnostic]] **semanticErrors** <br>
> `boolean` **hasNoDefaultLib** <br>
> [[<code>Node</code>|Interfaces#node]] **externalModuleIndicator** <br>
> `number` **nodeCount** <br>
> `number` **identifierCount** <br>
> `number` **symbolCount** <br>
> `boolean` **isOpen** <br>
> `string` **version** <br>
> [[<code>ScriptTarget</code>|Interfaces#scripttarget]] **languageVersion** <br>
> [[<code>Map&lt;string&gt;</code>|Interfaces#maptvalue]] **identifiers** <br>
> **getLineAndCharacterFromPosition** ( `number` **postion** ) <br>
> &nbsp; &nbsp; &nbsp; &nbsp; **returns** { `number` **line**, `number` **character** } <br>
> **getPositionFromLineAndCharacter** ( `number` **line**, `number` **character** ) <br>
> &nbsp; &nbsp; &nbsp; &nbsp; **returns** `number`

#### `SourceType` enum

> `0` **File**<br>
> `1` **String**

#### `Source`

> `SourceType` **type**<br>
> `string` **filename?**<br>
> `string` **contents?**

#### `StringSource` class 

> **implements:** [`Source`](#source)<br>
> <br>
> `SourceType` **type** = `SourceType.String`<br>
> **constructor** ( `string` **contents**, `string` **filename?**)<br>
> **resetCounter** ( ) <br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Resets the internal counter used to generate file names<br>

#### `FileSource` class 

> **implements:** [`Source`](#source)<br>
> <br>
> `SourceType` **type** = `SourceType.File`<br>
> **constructor** ( `string` **filename** )