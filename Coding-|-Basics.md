Coding rules requires only the basic knowledge of the C# programming language. This page is hoping to introduce the language to users who are strangers to it. 

[Rule samples](Rules | Samples) may provide further help and inspiration. 

### Value Assignment 
The most common statement is value assignment (or copying). The following code assigns new Editor ID `"MyNewForm"` to property `EditorId` of the `Target` form and then copies the value of property `Color` from the `Source` form to the `Target` form:

    Target.EditorId = "MyNewForm";
    Target.Color = Source.Color;

