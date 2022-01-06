# Overview 
Namespace items supply full namespace information on the compiled elements for all the types of elements listed below.

The type information can be parsed from a tree-like structure from any Quazal game's binary using Namespace Parser tool (formerly Dare Parser).

# Namespace types

0. `ParseTreeItem` (base class, is not parsed)
1. `NameSpaceItem` (extends `ParseTreeItem`)
2. `Declaration` (extends `NameSpaceItem`)
3. `DOClassDeclaration` (extends `Declaration`)
4. `DatasetDeclaration` (extends `Declaration`)
5. `TypeDeclaration` (extends `Declaration`)
6. `Variable` (extends `NameSpaceItem`)
7. `MethodDeclaration` (extends `Declaration`)
8. `RMC` (extends `Method`)
9. `Action` (extends `Method`)
10. `AdapterDeclaration` (extends `Declaration`)
11. `PropertyDeclaration` (extends `NameSpaceItem`)
12. `ProtocolDeclaration` (extends `Declaration`)
13. `Parameter` (extends `Variable`)
14. `ReturnValue` (extends `Variable`)
15. `ClassDeclaration` (extends `Declaration`)
16. `TemplateDeclaration` (extends `TypeDeclaration`)
17. `SimpleTypeDeclaration` (extends `TypeDeclaration`)
18. `TemplateInstance` (extends `TypeDeclaration`)
19. `DDLUnitDeclaration` (extends `Declaration`)
20. `DupSpaceDeclaration` (extends `Declaration`)
