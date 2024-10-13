Creating your own renderer is straightforward. Good examples to look at are the Html and Image renderer modules.

Most of the logic for positioning graphics, images and text is already done by the Renderer module. The Renderer module tries to provide enough information to make it easy to create renderers without having to worry about all of the context related logic.

1. Create an Output struct that your renderer will create for every virtual receipt print. For the image renderer the output contains a Vec of bytes and width / height information. Your output renderer should not make any calls to the filesystem, that should be left to the user of the renderer.

2. Decide if you want to support Page Mode. We recommend that you delegate the Page Mode complexities to the thermal_image module. See the HtmlRenderer module for an example of how to delegate the page mode logic. Delegating the page mode logic makes it easy to implement Page Mode, you just need to render the final page mode image.

3. Implement the OutputRenderer trait:

```rust
/// Implement the  Output Renderer in order to render to your own format.
///
/// The main Renderer takes care of all positioning of the xy coordinates.
///
/// You just need to render the elements at the provided xy and width height.
pub trait OutputRenderer<Output> {
    /// Do setup steps here for each page output
    /// This can get called multiple times
    fn begin_render(&mut self, context: &mut Context);

    /// Page mode has started
    fn page_begin(&mut self, _context: &mut Context);
    fn page_area_changed(
        &mut self,
        _context: &mut Context,
        _rotation: Rotation,
        _width: u32,
        _height: u32,
    );

    /// Page mode has ended
    fn page_end(&mut self, _context: &mut Context) {}

    /// Render the page mode area to the main paper
    fn render_page(&mut self, _context: &mut Context);

    /// Render vector graphics
    fn render_graphics(&mut self, context: &mut Context, graphics: &Vec<VectorGraphic>);

    /// Render images
    fn render_image(&mut self, context: &mut Context, image: &Image);

    /// Render text
    fn render_text(
        &mut self,
        context: &mut Context,
        spans: &Vec<TextSpan>,
        x_offset: u32,
        max_height: u32,
        text_justify: TextJustify,
    );

    /// Possibly render or do something with a device command
    fn device_command(&mut self, _context: &mut Context, _command: &DeviceCommand) {}

    /// During rendering, if there are any errors that
    /// would fail a test, return them in this call
    /// Generally gets called before page end
    fn get_render_errors(&mut self) -> Vec<String> {
        vec![]
    }

    /// End the render and return the output
    fn end_render(&mut self, context: &mut Context) -> Output;
}

```

Caveats:

Creating an OutputRenderer is mostly simple. The hardest part will be dealing with lining up rendered text at different scales to a common baseline. The Renderer module does not take care of the functionality since it is really dependent on the end fonts that are used.