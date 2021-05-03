Splitted the cheat sheet of Wesley Huang into more specific parts for easier finding the topics.
***
## Refresh Lookups on TypeScript

When you do edits on typescript, you may need to refresh the lookups on the client Side. Just use: `Q.reloadLookup("<LoookupKey>")`

_Retrieved from CustomerDialog.ts_
```
onSaveSuccess(response) {
    super.onSaveSuccess(response);

    Q.reloadLookup('Northwind.Customer');
}
```

***