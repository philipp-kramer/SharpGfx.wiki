The following code demonstrates a complete hello triangle program.

[[/images/triangle.PNG]] 

    using SharpGfx;
    using SharpGfx.Primitives;
    using SharpGfx.OpenGL;
    using SharpGfx.OpenGL.Shading;


_// a rendering is a view into a 3d scene that can be displayed in a window_

_// inheriting from CameraRendering adds the camera navigation possibility described below_

    public class TriangleRendering : Rendering
    {

_// device encapsulates backend specific functionality_

_// size defines the width and height of the rendering_

        public TriangleRendering(Device device, IVector2 size)
            : base(
                device,                       // abstract device
                size,                         // rendering size
                device.Color3(0.2f, 0, 0.2f)) // ambient color
        {

// the corners of the triangle in local coordinates

            float[] vertices =
            {
                -0.5f, -0.5f, 0.0f, 
                 0.5f, -0.5f, 0.0f, 
                 0.0f,  0.5f, 0.0f
            };
            var triangle = device.Object(
                device.World,            // this is a safety concept that will be discussed later
                "triangle",              // debug information
                new DirectMaterial(device, device.Color4(1, 0, 0, 0)), // the material describes the appearance of the object
                new VertexAttribute("positionIn", vertices, 3));       // information about the triangle relating directly to OpenGL shader code
            Scene.Add(triangle);                                       // Scene is a property of the super class Rendering containing all objects to be rendered
        }
    }

    internal static class Program
    {
        internal static void Main()
        {

// the Ogl prefix refers to the Device and Window implementation based directly on OpenGL

            var size = Window.Screen.Vector2(1024, 640);
            var device = new OglDevice();

            var window = new OglWindow("Demo", size);

// the window creation also sets up the OpenGL context needed by the rendering_

            using var rendering = new TriangleRendering(device, size);
            window.Show(rendering);
        }
    }

When started, navigation works as follows:
* Mouse move with left button pressed: look around
* Mouse wheel: zoom out and in
* Num-block 2468: move in axis direction
* Num-block 05: zoom out and in

Reference packages SharpGfx.OpenGL and SharpGfx.OpenGL.Shading - on Windows, this is sufficient.