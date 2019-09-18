Shallow Rendering, constrains the test to just a single component, so it doesnt indirectly assert behavior on a child.

Static Rendering is used to generate HTML from our React tree, great for analyzing the HTML structutre. Render returns a wrapper like other renderers in enzyme that parses HTML. Without Regex... hah