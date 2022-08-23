The following code demonstrates a complete hello triangle program.

[[/images/triangle.PNG]] 

_// Reference package SharpGfx.OpenGL on Linux_

_// Reference package SharpGfx.OpenTK on Windows_

    using SharpGfx;
    using SharpGfx.Primitives;
    using SharpGfx.OpenGL; // ...OpenTK on Windows
    using SharpGfx.OpenGL.Shading; // dito

// a rendering is a view into a 3d scene that can be displayed in a window

    public class TriangleRendering : CameraRendering
    {

// device encapsulates implementation specific functionality

// size defines the width and height of the rendering

        public TriangleRendering(Device device, IVector2 size, Camera camera)
            : base(
                device,                       // abstract device
                size,                         // rendering size
                device.Color3(0.2f, 0, 0.2f),
                camera) // ambient color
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
                new UniformMaterial(device, device.Color4(1, 0, 0, 0)), // the material describes the appearance of the object
                new VertexAttribute("positionIn", vertices, 3));        // information about the triangle relating directly to OpenGL shader code
            Scene.Add(triangle);                                        // Scene is a property of the super class Rendering containing all objects to be rendered
        }
    }

    internal static class Program
    {
        internal static void Main()
        {

// the Ogl prefix refers to the Device and Window implementation based directly on OpenGL

            var size = Window.Screen.Vector2(1024, 640);
            var device = new OglDevice(); // ...OtkDevice on Windows

            var camera = new FlyCamera(device.World, device.World.Origin3() + 5 * device.World.Unit3Z);
            var window = new OglWindow("Demo", size, camera); // ...OtkWindow on Windows

// the window creation also sets up the OpenGL context needed by the rendering_

            using var rendering = new TriangleRendering(device, size, camera);
            window.Show(rendering);
        }
    }
