# Inyección de dependencias por constructor
En Spring Boot, la anotación @Autowired se usa para la inyección de dependencias, pero hay alternativas que permiten más flexibilidad y control en la gestión de dependencias. 

## ¿Cómo se inyectan las dependencias en Spring Boot sin @Autowired?
Cuando usas la inyección por constructor en Spring Boot, no necesitas @Autowired. Spring detecta automáticamente las dependencias si tu clase es un bean de Spring (con @Component, @Service, @Repository, etc.).

1. Spring Boot escanea los componentes (@Component, @Service, @Repository, @Controller).
2. Crea automáticamente los Beans y los inyecta en los constructores.
3. No es necesario @Autowired porque Spring ya sabe qué dependencias inyectar.

## Ventajas de la Inyección por Constructor
✔ Mejor inmutabilidad (final en las dependencias).<br>
✔ Fácil de probar (puedes inyectar mocks en tests).<br>
✔ Más limpio y recomendado por Spring.<br>
✔ Evita problemas de inyección cíclica.

## Ejemplo de aplicación en SpringBoot
### Inmutabilidad y Seguridad
```java
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor  // (Lombok) Crea un constructor solo con los atributos final
public class MiServicio {

    private final MiRepositorio miRepositorio;  // Al declararlos final tenemos inmutabilidad

    public void hacerAlgo() {
        System.out.println("Usando repositorio: " + miRepositorio);
    }
}
```
✔ El uso de final garantiza que la dependencia no se pueda cambiar después de la inicialización.<br>
✔ Ayuda a detectar errores en tiempo de compilación si una dependencia falta.

### Facilidad de Pruebas Unitarias
Con la inyección por constructor, puedes crear fácilmente instancias de la clase en tests sin Spring.

```java
@ExtendWith(MockitoExtension.class)
class MiServicioTest {

    @Mock
    private MiRepositorio miRepositorio;

    private MiServicio miServicio;

    @BeforeEach
    void setUp() {
        miServicio = new MiServicio(miRepositorio); // Fácil de inyectar en pruebas
    }

    @Test
    void testObtenerDato() {
        when(miRepositorio.obtenerDato()).thenReturn("Dato de prueba");

        String resultado = miServicio.obtenerDato();

        assertEquals("Dato de prueba", resultado);
    }
}
```

### Evita la Inyección de Dependencias Cíclicas
Si dos clases se inyectan entre sí, Spring genera un error de inyección cíclica.
La inyección por constructor lo detecta en tiempo de arranque y te obliga a corregirlo.

Con @Autowired en campos, el problema podría pasar desapercibido hasta la ejecución.

### Compatible con @Bean y Configuraciones Personalizadas
Con la inyección por constructor, puedes definir manualmente tus dependencias con @Bean si lo necesitas. Te da más flexibilidad si necesitas instancias personalizadas.

```java
@Configuration
public class MiConfiguracion {

    @Bean
    public MiServicio miServicio(MiRepositorio miRepositorio) {
        return new MiServicio(miRepositorio);
    }
}
```

