```js
//{@dev
// hook `$type(url, "URLString")` to `URI_isValid(url)`
// hook `$type(url, "URLStringArray")` to `URI_isValid(url)`
if (global["Valid"]) {
    global["Valid"]["register"]("URLString", function(type, value) {
        return typeof value === "string" && URI_isValid(value);
    });
    global["Valid"]["register"]("URLStringArray", function(type, value) {
        if ( !Array.isArray(value) ) {
            return false;
        }
        for (var i = 0, iz = value.length; i < iz; ++i) {
            if (value[i] === undefined) {
                // skip sparse element
            } else if (typeof value[i] !== "string" || !URI_isValid(value[i])) {
                return false;
            }
        }
        return true;
    });
}
//}@dev
```