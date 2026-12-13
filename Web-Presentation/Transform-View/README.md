# Tranform View

Tranform View - a view that process domain data element by element and transforms it into HTML.

Using Transform View means thinking of this as a transformation where you have the model's data as input and its HTML as output.

## How It Works

Transform View idea - take domain-oriented data and convert it to HTML.

The key difference between Transform View and Template View is the way in which the view is organized. Template View is organized around the output.
Transform View is organized around separate transforms for each kind of inout element.
The transform is controlled by something like a simple loop that looks at each input element, finds the appropriate transform for that element, and then calls the transform on it.

## When to Use It

