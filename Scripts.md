## Listing all distinct OPTIONS calls
```
jq '.log.entries[] | {"url": .request.url, "method": .request.method} | select(.method | match("OPTIONS")) | {url} ' < sample.har | jq -s 'sort_by(.url)  | unique | .[] | .url' | sed -e 's|["'\'']||g'
```
## Find files with date + sort
```bash
find . -name "*.patch" | xargs ls -ltr
```