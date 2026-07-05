# 📁 Estructura del proyecto

.Exe:
https://epnecuador-my.sharepoint.com/:u:/g/personal/leonardo_defaz_epn_edu_ec/IQAn3qe8KRdSQLBv4hx6CkhrAfF6rW4giTM2bU1P4Twi_YE?e=n4W1UN
"""
Cafeteria/
 ├── src/
 │   ├── main/
 │   │   ├── java/
 │   │   ├── resources/
 │
 ├── target/
 │   ├── Cafeteria-1.0.jar
 │   ├── mods/ (dependencias)
 │
 ├── module-info.java
 ├── pom.xml
"""
1. mvn clean package

2. Intento inicial con jlink (NO recomendado)

Se intentó generar un runtime con:

jlink --module-path ... --add-modules com.example.cafeteria

Con problemas como:
PostgreSQL JDBC es un módulo automático
jlink no lo soporta correctamente
JavaFX también genera conflictos en modo modular
3. Solución final: jpackage directo

Se utilizó jpackage sin jlink:

jpackage `
--type exe `
--name Cafeteria `
--input target `
--main-jar Cafeteria-1.0.jar `
--main-class com.example.cafeteria.Launcher `
--dest output `
--win-menu `
--win-shortcut `
--vendor Byron
4. Se instalo el exe pero con una instalación compatiblecon windows
