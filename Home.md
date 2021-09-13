The following code demonstrates a hello triangle program.

    public class TriangleRendering : CameraRendering
    {
        public TriangleRendering(Device device, Size size)
            : base(
                device,                       // abstract device
                size,                         // rendering size
                device.Color3(0.2f, 0, 0.2f), // ambient color
                device.World.Point3(0, 0, 2)) // camera position
        {
            float[] vertices =
            {
                -0.5f, -0.5f, 0.0f, 
                 0.5f, -0.5f, 0.0f, 
                 0.0f,  0.5f, 0.0f
            };
            var triangle = device.Object(
                device.World,
                new UniformMaterial(device.Color4(1, 0, 0, 0)),
                ("positionIn", vertices, 3));
            Scene.Add(triangle);
        }
    }

    internal static class Program
    {
        internal static void Main()
        {
            // The Otk prefix refers to the Device and Window implementation using OpenTK
            var size = new System.Drawing.Size(1024, 640);
            var device = new OtkDevice();

            using var window = new OtkWindow(size, "Demo", false);
            // the window creation also sets up the open gl context needed by the rendering
            using var rendering = new TriangleRendering(device, size);
            window.Rendering = rendering;
            window.Run(60);
        }
    }

When started, navigation works as follows:
* Mouse: look around
* Num-block 2468: move in axis direction
* Num-block 05: zoom out and in
