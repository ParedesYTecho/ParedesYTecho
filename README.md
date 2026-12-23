<img src="assets/profile.svg" alt="Hola, soy ParedesYTecho. Aquí comparto lo que estoy construyendo." width="100%">

Construyo bots, paneles web y aplicaciones de Windows, y me gusta saber qué ocurre por debajo. Ahora desarrollo **Cerith**, un sistema de telemetría para Windows, y mantengo **SkullBoard** y **Werewolf**, dos bots de Discord con panel web.

## En lo que estoy trabajando

### [Cerith](https://github.com/ParedesYTecho/Cerith)

Métricas de hardware, rendimiento en videojuegos y uso de herramientas de IA en una aplicación nativa. Los proveedores leen los datos, un núcleo los normaliza y cada componente visual se suscribe a la métrica que necesita, sin depender de una fuente concreta.

**C# · .NET 10 · WinUI 3 · PresentMon · named pipes**  
Prototipo funcional en fase alfa, todavía sin instalador público.

[Código](https://github.com/ParedesYTecho/Cerith) · [Hoja de ruta](https://github.com/ParedesYTecho/Cerith/blob/main/docs/ROADMAP.md)

<table>
<tr>
<td width="50%" valign="top">
<h3>💀 SkullBoard</h3>
<p>Cuando un mensaje de Discord reúne suficientes 💀, el bot lo copia al tablón del servidor. Si llegan más reacciones, actualiza esa misma publicación en lugar de repetirla.</p>
<p>El panel, con acceso mediante Discord, muestra rankings y estadísticas y permite ajustar el canal y el umbral de cada servidor.</p>
<p><sub>Python · discord.py · Flask · PostgreSQL · JavaScript</sub></p>
<p><a href="https://github.com/ParedesYTecho/Skullboard"><b>Cómo está hecho</b></a> · <a href="https://skullboard.vercel.app/">Web</a></p>
</td>
<td width="50%" valign="top">
<h3>🌙 Werewolf</h3>
<p>Pueblo Duerme sin narrador: el bot reparte los roles en privado, dirige la noche, el debate y las votaciones, y mantiene separadas las partidas simultáneas.</p>
<p>Tiene 28 roles, tres modos de juego y una web con enciclopedia, historial y clasificaciones por servidor.</p>
<p><sub>Python · discord.py · Next.js · React · PostgreSQL</sub></p>
<p><a href="https://github.com/ParedesYTecho/Werewolf"><b>Cómo está hecho</b></a> · <a href="https://werewolfdashboard.vercel.app/">Web</a></p>
</td>
</tr>
</table>

El código de SkullBoard y Werewolf es privado. Sus repositorios públicos explican cómo funcionan y recogen los cambios de cada versión.
