# Transformations

Here is a list of transformations availabel in the config file.

## Literal Replace

_The most basic form of replacement._

### Pattern: `(["'])(?<target>.+)\1->(["'])(?<replacement>.+)\3`
#### Examples: `'l'->'w'`, `"Iron"->"Gold"`

Replaces each substring of the translation that matches the literal target sequence with the specified literal replacement sequence.

The replacement proceeds from the beginning of the string to the end,
for example, replacing `"aa"` with `"b"` in the string `"aaa"` will result in `"ba"` rather than `"ab"`.

## Regex Replace

_Advanced replacement._

### Pattern: `s(.)(?<pattern>.*?[^\\])\1(?<replace>.*)\1(?<flags>\w*)`
#### Examples: `s/(\w|^)s+(\W|$)/$1th$2/g`, `s/([nm])([ao])/$1y$2/ig`

Uses [sed inspired syntax](https://en.wikipedia.org/wiki/Sed#Substitution_command).

Replaces the first, or every (with the `g` flag), substring of the translation that matches the pattern with the given replacement string.

The replacement string may contain references to capture groups.

Note that backslashes (`\`) and dollar signs (`$`) in the replacement string may cause the results to be different than if it were being treated as a literal replacement string. Dollar signs may be treated as references to captured subsequences as described above, and backslashes are used to escape literal characters in the replacement string.

Given the regular expression `a*b`, the input `"aabfooaabfooabfoob"`, and the replacement string `"-"`,
with the `g` flag, this transformation would yield the string `"-foo-foo-foo-"`.
Without the `g` flag, it would yield `"-fooaabfooabfoob"`.

## `__asm__`

_You are a terrible person._

### Pattern `__asm__ (.)(?<pattern>.*?)\1g?(?<instructions>.*)`

#### Example:
```
__asm__ /(\s|^)(\w)/g 
NEW "java/lang/StringBuilder" 
DUP 
ALOAD 1 
INVOKESPECIAL "java/lang/StringBuilder" "<init>" "(Ljava/lang/String;)V" 
ALOAD 3 
INVOKEVIRTUAL "java/util/Random" "nextDouble" "()D" 
LDC double 0.3 
DCMPL 
IFGE POST_STUTTER 
ALOAD 2 
INVOKEVIRTUAL "java/lang/StringBuilder" "append" "(Ljava/lang/String;)Ljava/lang/StringBuilder;" 
LDC string "-" 
INVOKEVIRTUAL "java/lang/StringBuilder" "append" "(Ljava/lang/String;)Ljava/lang/StringBuilder;" 
LABEL POST_STUTTER 
ALOAD 2 
INVOKEVIRTUAL "java/lang/StringBuilder" "append" "(Ljava/lang/String;)Ljava/lang/StringBuilder;" 
INVOKEVIRTUAL "java/lang/Object" "toString" "()Ljava/lang/String;" 
ARETURN
```

Replace strings with inline [JVM instructions](https://en.wikipedia.org/wiki/Java_bytecode_instruction_listings).

If even regex replacement weren't potent enough, this is your last option without making an add-on.

If you don't already know, you may wish to read up on how it works.
[ASM](https://asm.ow2.io/) has a [user guide](https://asm.ow2.io/asm4-guide.pdf),
or there's the [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html).

You can also just [ask me](https://discord.gg/JEwXvYt) to write something for you.

### Instructions:

Tokens are read in series from the list. Whitespace, and the case of any non-string tokens are ignored.

An opcode mnemonic is read, followed immediately by any arguments it may have, until the list is emptied.

Here is a list of possible instructions:

### `LABEL LABELNAME`

Places the label called `LABELNAME`. This can be referred to by `LABELNAME` for other instructions.

### `CATCH START END HANDLER TYPE`

Catch any exceptions of type `TYPE` between the labels `START` and `END`, jumping to `HANDLER` if it gets caught.

### [`OPCODE`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitInsn-int-)

`NOP`, `ACONST_NULL`, `ICONST_M1`, `ICONST_0`, `ICONST_1`, `ICONST_2`, `ICONST_3`, `ICONST_4`, `ICONST_5`,
`LCONST_0`, `LCONST_1`, `FCONST_0`, `FCONST_1`, `FCONST_2`, `DCONST_0`, `DCONST_1`, `IALOAD`, `LALOAD`,
`FALOAD`, `DALOAD`, `AALOAD`, `BALOAD`, `CALOAD`, `SALOAD`, `IASTORE`, `LASTORE`, `FASTORE`, `DASTORE`,
`AASTORE`, `BASTORE`, `CASTORE`, `SASTORE`, `POP`, `POP2`, `DUP`, `DUP_X1`, `DUP_X2`, `DUP2`, `DUP2_X1`, `DUP2_X2`,
`SWAP`, `IADD`, `LADD`, `FADD`, `DADD`, `ISUB`, `LSUB`, `FSUB`, `DSUB`, `IMUL`, `LMUL`, `FMUL`, `DMUL`, `IDIV`, `LDIV`,
`FDIV`, `DDIV`, `IREM`, `LREM`, `FREM`, `DREM`, `INEG`, `LNEG`, `FNEG`, `DNEG`, `ISHL`, `LSHL`, `ISHR`, `LSHR`, `IUSHR`,
`LUSHR`, `IAND`, `LAND`, `IOR`, `LOR`, `IXOR`, `LXOR`, `I2L`, `I2F`, `I2D`, `L2I`, `L2F`, `L2D`, `F2I`, `F2L`, `F2D`, `D2I`,
`D2L`, `D2F`, `I2B`, `I2C`, `I2S`, `LCMP`, `FCMPL`, `FCMPG`, `DCMPL`, `DCMPG`, `IRETURN`, `LRETURN`, `FRETURN`,
`DRETURN`, `ARETURN`, `RETURN`, `ARRAYLENGTH`, `ATHROW`, `MONITORENTER`, `MONITOREXIT`

### [`OPCODE INTEGER`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitIntInsn-int-int-)

`BIPUSH`, `SIPUSH`, `NEWARRAY`

### [`OPCODE VAR`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitVarInsn-int-int-)

`ILOAD`, `LLOAD`, `FLOAD`, `DLOAD`, `ALOAD`, `ISTORE`, `LSTORE`, `FSTORE`, `DSTORE`, `ASTORE`, `RET`

### [`OPCODE "TYPE"`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitTypeInsn-int-java.lang.String-)

`NEW`, `ANEWARRAY`, `CHECKCAST`, `INSTANCEOF`

### [`OPCODE "OWNER" "NAME" "DESCRIPTOR"`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitFieldInsn-int-java.lang.String-java.lang.String-java.lang.String-)

`GETSTATIC`, `PUTSTATIC`, `GETFIELD`, `PUTFIELD`

### [`OPCODE "OWNER" "NAME" "DESCRIPTOR"`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitMethodInsn-int-java.lang.String-java.lang.String-java.lang.String-boolean-)

`INVOKEVIRTUAL`, `INVOKESPECIAL`, `INVOKESTATIC`, `INVOKEINTERFACE`

### [`OPCODE LABELNAME`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitJumpInsn-int-org.objectweb.asm.Label-)

`IFEQ`, `IFNE`, `IFLT`, `IFGE`, `IFGT`, `IFLE`, `IF_ICMPEQ`, `IF_ICMPNE`, `IF_ICMPLT`, `IF_ICMPGE`, `IF_ICMPGT`,
`IF_ICMPLE`, `IF_ACMPEQ`, `IF_ACMPNE`, `GOTO`, `JSR`, `IFNULL`, `IFNONNULL`

### [`LDC CONSTANTTYPE CONSTANTVALUE`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitLdcInsn-java.lang.Object-)

`CONSTANTTYPE` is one of `INT`/`INTEGER`, `LONG`, `FLOAT`, `DOUBLE`, `STRING`, `CLASS`/`TYPE`.

For `INT`/`INTEGER`, `LONG`, `FLOAT`, `DOUBLE` and `STRING`, `CONSTANTVALUE` is written just as a literal of that type.

For `CLASS`/`TYPE`, `CONSTANTVALUE` is the descriptor of the type, wrapped in quotes.

### [`IINC VAR`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitIincInsn-int-int-)

### [`TABLESWITCH MIN MAX DEFAULT LABELNAME...`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitTableSwitchInsn-int-int-org.objectweb.asm.Label-org.objectweb.asm.Label...-)

### [`LOOKUPSWITCH COUNT DEFAULT KEYS[COUNT] LABELS[COUNT]`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitLookupSwitchInsn-org.objectweb.asm.Label-int:A-org.objectweb.asm.Label:A-)

### [`MULTIANEWARRAY "TYPE" DIMENSIONS`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitMultiANewArrayInsn-java.lang.String-int-)

---

These instructions are put in the body of a static method, where the arguments (local variables) are the [captured groups of the pattern](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#cg).

For example, to load the full match onto the operand stack, use `ALOAD 0`. To load the first capture group, use `ALOAD 1`, etc.

There's an additional [Random](https://docs.oracle.com/javase/8/docs/api/java/util/Random.html) instance as the final argument, which is seeded with the [hash code](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--) of the translation string.

With the `g` flag, all occurrences in the translation are replaced. Without it, match and replace the full string only if the pattern matches.
