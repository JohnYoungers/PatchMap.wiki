A `FieldMap` is used to map a single field in your Source object:

![fieldmap_basic](https://user-images.githubusercontent.com/6578515/46870139-6c265a80-cdf3-11e8-9cf6-529f6383df35.gif)


***

`Fieldmap` has several optional hooks, the first of which is `PostMap`, which will run whenever the target field has changed:

![postmap_defined](https://user-images.githubusercontent.com/6578515/46870141-6cbef100-cdf3-11e8-95c7-b773b1965000.gif)


Like all of the hooks, you can also define the method inline anonymously:

![postmap_anonymous](https://user-images.githubusercontent.com/6578515/46870140-6cbef100-cdf3-11e8-9fb0-a6769b38c0d5.gif)

Common usages for `PostMap` would be enforcing validation and triggers (i.e. 'if this field changes then this field should be updated like so' or 'if this field changes the values should be logged').

***
