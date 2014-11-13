#### `CompilerOptions`

> `boolean` **fullTypeCheckMode** ` default: false `

#### `Diagnostic`

> [[<code>SourceFile</code>|Interfaces#sourcefile-interface]] **file**<br>
> `number` **start**<br>
> `number` **length** <br>
> `string` **messageText** <br>
> [[<code>DiagnosticCategory</code>|]] **category**<br>
> `number` **code** <br>

#### `Map<TValue>`

> `TValue` _some\_key_ <br>
> `TValue` _another\_key_ <br>
> `TValue` . . . 

&nbsp; &nbsp; Works just like an object where values are of type `TValue`

#### `SourceFile` interface

> `string` **filename** <br>
> `string` **text** <br>
> `string[]` **amdDependencies** <br>
> `FileReference[]` **referencedFiles** <br>
> [[<code>Diagnostic[]</code>|Interfaces#diagnostic]] **syntacticErrors** <br>
> [[<code>Diagnostic[]</code>|Interfaces#diagnostic]] **semanticErrors** <br>
> `boolean` **hasNoDefaultLib** <br>
> `Node` **externalModuleIndicator** <br>
> `number` **nodeCount** <br>
> `number` **identifierCount** <br>
> `number` **symbolCount** <br>
> `boolean` **isOpen** <br>
> `string` **version** <br>
> `ScriptTarget` **languageVersion** <br>
> [[<code>Map&lt;string&gt;</code>|Interfaces#maptvalue]] **identifiers** <br>
> ###### getLineAndCharacterFromPosition(`number` postion)
> &nbsp; &nbsp; **returns** { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; `number` **line** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; `number` **character** <br>
> &nbsp; &nbsp; }
> ###### getPositionFromLineAndCharacter(`number` line, `number` character)
> &nbsp; &nbsp; **returns** `number` <br>
    