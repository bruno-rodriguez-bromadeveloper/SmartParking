# SmartParking

SmartParking es una aplicación Android empresarial desarrollada bajo el patrón de Clean Architecture, Jetpack Compose y UDF/MVI. Esta aplicación permite consultar datos, hacer check-in de furgonetas que llegan al recinto del festival, listar usuarios con Paging y, en futuras fases, integrará soporte de cámara para reconocimiento automático de matrículas (OCR).

## Estructura de la Arquitectura
El proyecto sigue un enfoque multimódulo estricto:

- `:app` - Punto de entrada de la app (Koin, Navegación).
- `:presentation` - Capa UI con Jetpack Compose y ViewModels (MVI).
- `:data` - Repositorios concretos y orquestación de caché local vs red.
- `:database` - Base de datos local (Room)
- `:network` - Comunicaciones API (Retrofit) y endpoints.
- `:domain` - Reglas de negocio puras, interfaces de repositorios y UseCases.
- `:core` - Fundamentos técnicos y utilidades transversales (DispatcherProvider, Resource, etc).

## Historial de Cambios / Changelog

* **2026-12-16**: Inicialización del repositorio base.
