# Composite: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role      | Responsibility                                                                                  |
| --------- | ----------------------------------------------------------------------------------------------- |
| Component | Declares the interface for objects in the composition; the common operation(s) leaves and composites share. In the transparent variant it also declares the default child-management API (`Add`/`Remove`/`GetChild`). |
| Leaf      | Represents a leaf object with no children; implements the common operation directly. Has no children to manage. |
| Composite | Stores child Components, implements the common operation by iterating and recursing into children, and defines child-management operations. |
| Client    | Manipulates objects in the composition through the Component interface, treating leaves and composites uniformly. |

The Client only ever holds the **Component** type. Because the Composite implements the same
operation by delegating to its children, the Client can call one method on the root and have
it fan out across the entire tree without knowing the shape or depth.

## Text UML / ASCII class diagram

```
                +------------------------------+
                |        <<abstract>>          |
                |         Component            |
                +------------------------------+
                | + Operation()                |
                | + Add(Component)   (transparent only)
                | + Remove(Component)(transparent only)
                | + GetChild(int)    (transparent only)
                +---------------+--------------+
                                ^
                  +-------------+--------------+
                  |                            |
        +---------+--------+        +----------+-----------+
        |       Leaf       |        |      Composite       |
        +------------------+        +----------------------+
        | + Operation()    |        | - children : List<Component>
        +------------------+        | + Operation()        |  <-- iterates children,
                                    | + Add(Component)     |      calls child.Operation()
                                    | + Remove(Component)  |      (recursion)
                                    | + GetChild(int)      |
                                    +----------+-----------+
                                               |
                                               | 0..* children
                                               v
                                          Component
                                   (a child may be a Leaf
                                    OR another Composite)

   Client ---- uses ----> Component   (never branches on Leaf vs Composite)
```

The recursive edge — `Composite` *has-a* collection of `Component`, and a child may itself be
a `Composite` — is what produces an arbitrarily deep tree.

## Transparent vs safe composite (the design choice)

| Aspect                | Transparent composite                         | Safe composite                                |
| --------------------- | --------------------------------------------- | --------------------------------------------- |
| Child-management API  | On `Component` (every node has Add/Remove)    | Only on `Composite`                           |
| Uniformity            | Maximal: client holds one type, never casts   | Reduced: client must know it has a composite  |
| Type safety           | Weak: Leaf inherits Add/Remove that must fail | Strong: Leaf has no child API to misuse       |
| Leaf's Add/Remove     | Must throw `NotSupportedException` (or no-op) | Does not exist (compile error to call)        |
| GoF recommendation    | Emphasizes transparency                       | Emphasizes safety                             |
| .NET recommendation   | Use only when uniform handling dominates      | Default: prefer compile-time safety           |

There is no copy that is both fully uniform and fully type-safe — this is the irreducible
Composite trade-off. Decide by who builds the tree: library code that hands clients finished
trees can afford transparent (clients only read); code where clients assemble trees benefits
from safe (the compiler stops `leaf.Add(x)`).

## API surface that embodies Composite in .NET

### `System.Xml.Linq` — `XNode` / `XContainer` / `XElement`

```csharp
namespace System.Xml.Linq
{
    public abstract class XNode : XObject { }                 // Component
    public abstract class XContainer : XNode                  // Composite base
    {
        public IEnumerable<XNode> Nodes();
        public IEnumerable<XElement> Elements();
        public void Add(object? content);
    }
    public class XElement : XContainer { }                    // Composite
    public class XText : XNode { }                            // Leaf
    public class XComment : XNode { }                         // Leaf
}
```

`XElement.Descendants()` and `DescendantNodes()` are tree traversals over this Composite.

### `System.IO` — `FileSystemInfo` / `DirectoryInfo` / `FileInfo`

```csharp
namespace System.IO
{
    public abstract class FileSystemInfo { public string Name { get; } }   // Component
    public sealed class FileInfo : FileSystemInfo { public long Length { get; } } // Leaf
    public sealed class DirectoryInfo : FileSystemInfo                       // Composite
    {
        public FileSystemInfo[] GetFileSystemInfos();   // children (leaves + composites)
        public DirectoryInfo[]  GetDirectories();
        public FileInfo[]       GetFiles();
    }
}
```

### `System.Collections.Generic.IEnumerable<T>` (idiomatic traversal)

```csharp
namespace System.Collections.Generic
{
    public interface IEnumerable<out T> : IEnumerable
    {
        IEnumerator<T> GetEnumerator();
    }
    public interface IEnumerator<out T> : IDisposable, IEnumerator
    {
        T Current { get; }
        // bool MoveNext(); void Reset(); from IEnumerator
    }
}
```

Implementing `IEnumerable<Node>` on the Component lets `foreach`, LINQ, and collection
expressions walk the whole tree; `yield return` makes the recursive walk lazy.

## Consequences (benefits and liabilities)

| Benefits                                                                | Liabilities                                                                 |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Clients treat leaves and composites uniformly — no type branching        | Can make the design overly general; hard to restrict what a composite holds |
| Easy to add new Leaf or Composite kinds (open for extension)             | Type constraints on children must be enforced at runtime, not by the type system |
| Recursive operations are simple — the Composite delegates to children    | Transparent variant forces leaves to carry meaningless child-management methods |
| Naturally models arbitrary-depth part-whole hierarchies                  | Deep trees risk stack overflow on naive recursion; cycles cause infinite loops |
| Matches BCL shapes (XML, file system, UI trees), so it feels native      | Aggregating operations (e.g. caching `Size`) need invalidation on mutation  |

## Relationship to other patterns

- **Decorator**: also recursive and shares a common base type, but a Decorator wraps exactly
  ONE component to add responsibilities; a Composite aggregates MANY. They are often combined:
  decorate leaves inside a composite tree.
- **Iterator**: used to traverse a Composite. In .NET this is `IEnumerable<T>`/`yield`.
- **Visitor**: lets you add new operations across a Composite tree without editing the node
  classes; the Visitor's recursion mirrors the tree's structure.
- **Chain of Responsibility**: the child-to-parent link in a transparent composite can also
  support a chain that passes a request up to an enclosing component.
- **Flyweight**: lets you share leaf nodes when a tree has many identical leaves.

## Sources

- DotNetTutorials, Composite Design Pattern in C#:
  https://dotnettutorials.net/lesson/composite-design-pattern/
- Microsoft Learn, `System.Xml.Linq.XNode`:
  https://learn.microsoft.com/dotnet/api/system.xml.linq.xnode
- Microsoft Learn, `System.Xml.Linq.XElement`:
  https://learn.microsoft.com/dotnet/api/system.xml.linq.xelement
- Microsoft Learn, `System.IO.FileSystemInfo`:
  https://learn.microsoft.com/dotnet/api/system.io.filesysteminfo
- Microsoft Learn, `System.IO.DirectoryInfo`:
  https://learn.microsoft.com/dotnet/api/system.io.directoryinfo
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1

Verified 2026-06-20.
