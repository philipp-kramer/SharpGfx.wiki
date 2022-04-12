This graphics framework is geared towards OpenGL and is used in an introductory lecture on computer graphics. It is designed to abstract from the specific graphics package used, although some fundamental OpenGL concepts come through in the API of this framework to keep the implementation simple and prevent any impact on performance. From the usage point of view, the framework has some similarity to the three.js graphics framework. Each specific low-level graphics API to be supported needs to be implemented in a backend. Currently there is only one, namely OpenTK that is a .NET wrapper for OpenGL.

The following code demonstrates a complete hello triangle program.

[[/images/triangle.PNG]] 

    using SharpGfx.OpenTK;

_// a rendering is a view into a 3d scene that can be displayed in a window_

_// inheriting from CameraRendering adds the camera navigation possibility described below_

    public class TriangleRendering : CameraRendering
    {

_// device encapsulates backend specific functionality_

_// size defines the width and height of the rendering_

        public TriangleRendering(
            Device device, 
            Size size) 
            : base(
                device,                       // abstract device
                size,                         // rendering size
                device.Color3(0.2f, 0, 0.2f), // ambient color
                device.World.Point3(0, 0, 2)) // camera position
        {

// the corners of the triangle in local coordinates

            float[] vertices =
            {
                -0.5f, -0.5f, 0.0f, 
                 0.5f, -0.5f, 0.0f, 
                 0.0f,  0.5f, 0.0f
            };
            var triangle = device.Object(
                device.World,                                   // this is a safety concept that will be discussed later
                new UniformMaterial(device.Color4(1, 0, 0, 0)), // the material describes the appearance of the object
                ("positionIn", vertices, 3));                   // information about the triangle relating directly to OpenGL shader code
            Scene.Add(triangle);                                // Scene is a property of the super class Rendering containing all objects to be rendered
        }
    }

    internal static class Program
    {
        internal static void Main()
        {

_// the Otk prefix refers to the Device and Window implementation using OpenTK_

            var size = new System.Drawing.Size(1024, 640);
            var device = new OtkDevice();

            using var window = new OtkWindow(size, "Demo", false);

_// the window creation also sets up the OpenGL context needed by the rendering_

            using var rendering = new TriangleRendering(device, size);
            window.Rendering = rendering;
            window.Run(60);
        }
    }

When started, navigation works as follows:
* Mouse: look around
* Num-block 2468: move in axis direction
* Num-block 05: zoom out and in
