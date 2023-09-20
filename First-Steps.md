The following code demonstrates a complete hello triangle program.

[[/images/triangle.PNG]] 

    // It is sufficient to reference package SharpGfx.OpenTK, the other needed packages will be included automatically

    using SharpGfx;
    using SharpGfx.OpenGL;
    using SharpGfx.OpenGL.OpenTK;
    using SharpGfx.OpenGL.Materials;

    // a rendering is a view into a 3d scene that can be displayed in a window

    public class TriangleRendering : CameraRendering
    {
        // device encapsulates implementation specific functionality
        // size defines the width and height of the rendering

        public TriangleRendering(OpenGlDevice device, Camera camera)
            : base(
                device,                       // abstract device
                device.Color3(0.2f, 0, 0.2f), // ambient color
                camera)
        {
            float[] vertices =                                              // the corners of the triangle in local coordinates
            {
                -0.5f, -0.5f, 0.0f,
                0.5f, -0.5f, 0.0f,
                0.0f,  0.5f, 0.0f
            };
            var body = device.Surface(                                         // a body defines the appearance of an object
                new EmissiveMaterial(device.GL, device.Color4(1, 0, 0, 1)), // the material describes the appearance of the object
                new GlPositionSurfaceAttribute(vertices));                               // vertex positions used in OpenGL shader code
            var instance = device.Instance(device.World, "triangle", body); // a body can be place into the world by making an instance out of it
            // instances can be rotated, scaled and translated by e.g. instance.Scale(3);
            Scene.Add(instance); // Scene is a property of the indirect super class Rendering containing all objects to be rendered
        }
    }

    internal static class Program
    {
        internal static void Main()
        {
            var device = new OpenTkDevice();
            var world = device.World;
            var camera = new OrbitCamera(world, world.Point3(0, 0, 0), 5);
            var window = new OpenTkWindow("Demo", 1024, 640, camera);
            // the window creation also sets up the open gl context needed by the rendering
            using var rendering = new TriangleRendering(device, camera);
            window.Show(rendering);
        }
    }
