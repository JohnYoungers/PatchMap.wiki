`PatchMap` is a .Net library intended to simplify the process of creating and updating entities in your REST based applications.

After defining a map for an entity (a `Blog`, for example), you can Insert, Update, and Patch that entity using the same code:

```C#
[RoutePrefix("api/blogs")]
public class BlogsController : BaseController
{
    public BlogsController(ExampleContext dbContext) : base(dbContext) { }

    [HttpPost, Route("")]
    public PatchCommandResult<BlogViewModel> Insert(BlogViewModel blog)
    {
        return new BlogPatchCommand(DbContext).Execute(null, blog.ToPatchOperations());
    }

    [HttpPut, Route("{id}")]
    public PatchCommandResult<BlogViewModel> Update(int id, BlogViewModel blog)
    {
        return new BlogPatchCommand(DbContext).Execute(id, blog.ToPatchOperations());
    }

    [HttpPatch, Route("{id}")]
    public PatchCommandResult<BlogViewModel> Patch(int id, List<JsonPatch> patches)
    {
        return new BlogPatchCommand(DbContext).Execute(id, patches.ToPatchOperations<BlogViewModel>());
    }
}
```

The library consists of three parts:

1. A method to convert [HTTP Patch messages](https://github.com/jayoungers/PatchMap/wiki/PATCH-HTTP-Messages) into a list of `PatchOperation`.
1. A method to convert any `object` into a list of `PatchOperation`.
1. A `Mapper`, which can take some sort of Entity and a list of `PatchOperation`, and given a set of defined [Maps](https://github.com/jayoungers/PatchMap/wiki/Field-Map), apply the `PatchOperation`s to the target Entity.