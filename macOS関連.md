## UTIタイプ判定

```js
ObjC.import('Cocoa')
path = '~/Document/example.txt'
type = 'public.text'
p = $(path).stringByStandardizingPath
u = $.NSURL.alloc.initFileURLWithPath(p)
v = $()
k = $.NSURLTypeIdentifierKey
e = $()
u.getResourceValueForKeyError(v,k,e)
if (!e.isNil()) {
    let s1 = e.localizedDescription.js
    let s2 = e.localizedRecoverySuggestion.js || ''
    throw s1+s2
}
$.NSWorkspace.sharedWorkspace.typeConformsToType(v,type)
```

## NSString NSData 変換

```js
contents = 'Think different.'
encoding = $.NSUTF8StringEncoding

data = $(contents).dataUsingEncoding(encoding)
text = $.NSString.alloc.initWithDataEncoding(data,encoding)
```
