This strips out markup tags, basically anything between < and >.

|Parameter Position|Required|Default|Description|
|------------------|--------|-------|-----------|
|1|No|true|This determines whether the tags are replaced by ' ' or ''|

This is an equivalent to the Javascript `String.replace(/<[^>]*?>/g, addSpace ? ' ' : '');`

```smarty
{$articleTitle|strip_tags}
{$articleTitle|strip_tags:false}
```

see http://www.smarty.net/docs/en/language.modifier.strip.tags.tpl for details