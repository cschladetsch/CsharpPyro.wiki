# Pathname Elements

See [Pathname](Core/Pathname.cs).

Can be one of the:

* Separator: '/'
* [Identifier](Identifier)
* [Parent Specifier](PathnameParent)

## Examples

* '/foo/bar': an absolute path
* 'foo/bar': a relative path
* '^/bar': search in the parent of the current scope for an object.
