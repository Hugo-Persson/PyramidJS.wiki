The general structure of relationships is defining a get function in the model that returns what you expect, for example if you have folder model that has many files related to it the folder model would have this get function:
```typescript
public get files(): Promise<Array<File>>{
   return this.oneToMany<File>(File,"id","folderId");
}
// And if you have a Folder object and want to get all files you use
await folder.files;
```



# oneToOne()
You should use this function 
# oneToMany()

# manyToMany()