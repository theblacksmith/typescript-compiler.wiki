#### `CompilerOptions`

> `boolean` **fullTypeCheckMode** ` default: false `

#### `Diagnostic`

> `SourceFile` **file**<br>
> `number` **start**<br>
> `number` **length** <br>
> `string` **messageText** <br>
> `DiagnosticCategory` **category**<br>
> `number` **code** <br>

#### `SourceFile` interface

> `string` **filename** <br>
> `string` **text** <br>
> `string[]` **amdDependencies** <br>
> `FileReference[]` **referencedFiles** <br>
> `Diagnostic[]` **syntacticErrors** <br>
> `Diagnostic[]` **semanticErrors** <br>
> `boolean` **hasNoDefaultLib** <br>
> `Node` **externalModuleIndicator** <br>
> `number` **nodeCount** <br>
> `number` **identifierCount** <br>
> `number` **symbolCount** <br>
> `boolean` **isOpen** <br>
> `string` **version** <br>
> `ScriptTarget` **languageVersion** <br>
> `Map<string,string>` **identifiers** <br>
> ###### getLineAndCharacterFromPosition(`number` postion)
> &nbsp; &nbsp; **returns** { <br>
> &nbsp; &nbsp; &nbsp; &nbsp; `number` **line** <br>
> &nbsp; &nbsp; &nbsp; &nbsp; `number` **character** <br>
> &nbsp; &nbsp; }
> ###### getPositionFromLineAndCharacter(`number` line, `number` character)
> &nbsp; &nbsp; **returns** `number` <br>
    