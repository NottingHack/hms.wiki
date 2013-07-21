The developers don't subscribe to the various code style holy wars - we all use various styles and some of us even use different styles at different times!

That said, we do agree that having a consistent style across the project is a good thing, so below are the guidelines for formatting code you are contributing to this project.

## Indentation

Code blocks (if, for, foreach, etc) in files other than views should always use braces.  Braces should be on a newline.

e.g.

    if (expression)
    {
        // Do something fun
    }
    elseif
    {
        // Do something else
    }

In a view, you can also use PHP's alternate syntax:

    foreach (array as variable):
        // Do something
    endforeach;

This allows easier and more readable inclusion of HTML within your block.  By preference, use the first form, unless you need to include HTML in your block.