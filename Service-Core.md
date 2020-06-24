# Service Core System

## General

The service system provides a way to add singletons to the project without the need to have GameObjects or MonoBehaviours.
Services are native C# classes which implement the `IService` interface.
Hence, the services also provide a way to abstract away from MonoBehaviours.

Whenever you need a centralized functionality that needs to be accessible globally, you can use services to realize it

## Usage

The central component of the service system is the `ServiceManager`.
It is the only component which needs to be placed on a GameObject.
However, you do not need to set up the GameObject yourself.
Whenever you use the `ServiceManager`, it automatically generates an instance on a GameObject and sets it up.

### Registration of Services

You can register a service by calling `ServiceManager.RegisterService(service)`.
After that, the service is available and can be addressed.

Registering the service automatically initialize it.

## Bootstrappers

## Updateable Services

## Example Scene