![icon](https://user-images.githubusercontent.com/96781073/195269530-72409226-c99d-4711-9100-67e9be6946ea.png)

[PackageCommandMetadata("My custom command")]
internal class MyCustomPackageCommand : IPackageCommand 
{
    public void Execute(IPackage package, string packagePath)
    {
        throw new NotImplementedException();
    }
}