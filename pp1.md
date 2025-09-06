<html>
<body>
<!--StartFragment--><h1 data-start="157" data-end="211">📌 Wiki – Proyecto ABC (Sistema de Monitoreo Remoto)</h1>
<h2 data-start="213" data-end="273">1. Requerimientos Funcionales (RF) y No Funcionales (RNF)</h2>
<h3 data-start="275" data-end="312">✅ Requerimientos Funcionales (RF)</h3>
<ol data-start="313" data-end="1248">
<li data-start="313" data-end="418">
<p data-start="316" data-end="418">El sistema debe permitir a los usuarios <strong data-start="356" data-end="395">registrar y administrar ubicaciones</strong> (casa, oficina, etc.).</p>
</li>
<li data-start="419" data-end="554">
<p data-start="422" data-end="554">Los usuarios deben poder <strong data-start="447" data-end="478">definir reglas de monitoreo</strong> (ejemplo: enviar alerta si se abre una ventana estando desocupada la casa).</p>
</li>
<li data-start="555" data-end="637">
<p data-start="558" data-end="637">Debe existir un <strong data-start="574" data-end="593">botón de pánico</strong> (físico o móvil) con disponibilidad máxima.</p>
</li>
<li data-start="638" data-end="734">
<p data-start="641" data-end="734">El sistema debe <strong data-start="657" data-end="682">enviar notificaciones</strong> vía SMS, llamadas o app a familiares y autoridades.</p>
</li>
<li data-start="735" data-end="806">
<p data-start="738" data-end="806">Los clientes deben tener acceso mediante <strong data-start="779" data-end="805">aplicación móvil y web</strong>.</p>
</li>
<li data-start="807" data-end="889">
<p data-start="810" data-end="889">El sistema debe generar <strong data-start="834" data-end="869">reportes de eventos y monitoreo</strong> en rangos de fecha.</p>
</li>
<li data-start="890" data-end="981">
<p data-start="893" data-end="981">El sistema debe permitir la <strong data-start="921" data-end="947">visualización en mapas</strong> de ubicaciones, estado y alertas.</p>
</li>
<li data-start="982" data-end="1066">
<p data-start="985" data-end="1066">El sistema debe <strong data-start="1001" data-end="1050">registrar todas las actividades de operadores</strong> para auditoría.</p>
</li>
<li data-start="1067" data-end="1157">
<p data-start="1070" data-end="1157">Se debe poder realizar <strong data-start="1093" data-end="1126">analítica de datos históricos</strong> para predicción de incidentes.</p>
</li>
<li data-start="1158" data-end="1248">
<p data-start="1162" data-end="1248">Los operadores de la central deben gestionar y responder a las alarmas en tiempo real.</p>
</li>
</ol>
<h3 data-start="1250" data-end="1291">✅ Requerimientos No Funcionales (RNF)</h3>
<ol data-start="1292" data-end="1896">
<li data-start="1292" data-end="1342">
<p data-start="1295" data-end="1342">Procesamiento de una señal en <strong data-start="1325" data-end="1341">&lt; 2 segundos</strong>.</p>
</li>
<li data-start="1343" data-end="1395">
<p data-start="1346" data-end="1395">Efectividad de nuevas reglas en <strong data-start="1378" data-end="1394">&lt; 5 segundos</strong>.</p>
</li>
<li data-start="1396" data-end="1457">
<p data-start="1399" data-end="1457">Disponibilidad del sistema central: <strong data-start="1435" data-end="1456">99,95% (7x24x365)</strong>.</p>
</li>
<li data-start="1458" data-end="1562">
<p data-start="1461" data-end="1562">Capacidad de procesar <strong data-start="1483" data-end="1508">10,000 señales/minuto</strong>, con tolerancia a picos de <strong data-start="1536" data-end="1561">50,000 señales/minuto</strong>.</p>
</li>
<li data-start="1563" data-end="1605">
<p data-start="1566" data-end="1605">Tiempo de login máximo: <strong data-start="1590" data-end="1604">3 segundos</strong>.</p>
</li>
<li data-start="1606" data-end="1670">
<p data-start="1609" data-end="1670">Consultas de ubicaciones, eventos y reglas: <strong data-start="1653" data-end="1669">&lt; 2 segundos</strong>.</p>
</li>
<li data-start="1671" data-end="1715">
<p data-start="1674" data-end="1715">Generación de reportes: <strong data-start="1698" data-end="1714">&lt; 3 segundos</strong>.</p>
</li>
<li data-start="1716" data-end="1771">
<p data-start="1719" data-end="1771">Alarma por pérdida de comunicación: <strong data-start="1755" data-end="1770">&lt; 1 segundo</strong>.</p>
</li>
<li data-start="1772" data-end="1836">
<p data-start="1775" data-end="1836">Cambios tecnológicos en sensores: máximo <strong data-start="1816" data-end="1835">20 horas/hombre</strong>.</p>
</li>
<li data-start="1837" data-end="1896">
<p data-start="1841" data-end="1896">Inclusión de un nuevo país: máximo <strong data-start="1876" data-end="1895">40 horas/hombre</strong>.</p>
</li>
</ol>
<hr data-start="1898" data-end="1901">
<h2 data-start="1903" data-end="1959">2. Historias de Usuario (con criterios de aceptación)</h2>
<ol data-start="1961" data-end="4059">
<li data-start="1961" data-end="2226">
<p data-start="1964" data-end="2098"><strong data-start="1964" data-end="1980">Como usuario</strong>, quiero registrar múltiples ubicaciones para monitorear (casa, oficina, etc.), <strong data-start="2060" data-end="2095">para tener control centralizado</strong>.</p>
<ul data-start="2102" data-end="2226">
<li data-start="2102" data-end="2166">
<p data-start="2104" data-end="2166">✔ CA: El usuario puede agregar, editar y eliminar ubicaciones.</p>
</li>
<li data-start="2170" data-end="2226">
<p data-start="2172" data-end="2226">✔ CA: Cada ubicación debe quedar asociada a su cuenta.</p>
</li>
</ul>
</li>
<li data-start="2228" data-end="2458">
<p data-start="2231" data-end="2330"><strong data-start="2231" data-end="2247">Como usuario</strong>, quiero definir reglas de monitoreo, <strong data-start="2285" data-end="2327">para automatizar acciones ante eventos</strong>.</p>
<ul data-start="2334" data-end="2458">
<li data-start="2334" data-end="2389">
<p data-start="2336" data-end="2389">✔ CA: La regla entra en vigor en máximo 5 segundos.</p>
</li>
<li data-start="2393" data-end="2458">
<p data-start="2395" data-end="2458">✔ CA: Se permite asociar acciones como SMS, llamadas o alarmas.</p>
</li>
</ul>
</li>
<li data-start="2460" data-end="2648">
<p data-start="2463" data-end="2547"><strong data-start="2463" data-end="2479">Como usuario</strong>, quiero tener un botón de pánico, <strong data-start="2514" data-end="2544">para pedir ayuda inmediata</strong>.</p>
<ul data-start="2551" data-end="2648">
<li data-start="2551" data-end="2597">
<p data-start="2553" data-end="2597">✔ CA: El botón puede ser físico o digital.</p>
</li>
<li data-start="2601" data-end="2648">
<p data-start="2603" data-end="2648">✔ CA: La alerta llega en menos de 2 segundos.</p>
</li>
</ul>
</li>
<li data-start="2650" data-end="2878">
<p data-start="2653" data-end="2755"><strong data-start="2653" data-end="2669">Como usuario</strong>, quiero recibir notificaciones al detectar intrusión, <strong data-start="2724" data-end="2752">para reaccionar a tiempo</strong>.</p>
<ul data-start="2759" data-end="2878">
<li data-start="2759" data-end="2817">
<p data-start="2761" data-end="2817">✔ CA: Se envían notificaciones por SMS, llamada y app.</p>
</li>
<li data-start="2821" data-end="2878">
<p data-start="2823" data-end="2878">✔ CA: La notificación se genera en menos de 2 segundos.</p>
</li>
</ul>
</li>
<li data-start="2880" data-end="3076">
<p data-start="2883" data-end="2988"><strong data-start="2883" data-end="2899">Como usuario</strong>, quiero consultar reportes de monitoreo por fechas, <strong data-start="2952" data-end="2985">para analizar eventos pasados</strong>.</p>
<ul data-start="2992" data-end="3076">
<li data-start="2992" data-end="3046">
<p data-start="2994" data-end="3046">✔ CA: El reporte se genera en menos de 3 segundos.</p>
</li>
<li data-start="3050" data-end="3076">
<p data-start="3052" data-end="3076">✔ CA: Se puede exportar.</p>
</li>
</ul>
</li>
<li data-start="3078" data-end="3307">
<p data-start="3081" data-end="3203"><strong data-start="3081" data-end="3098">Como operador</strong>, quiero visualizar en un mapa el estado de ubicaciones, <strong data-start="3155" data-end="3200">para gestionar emergencias en tiempo real</strong>.</p>
<ul data-start="3207" data-end="3307">
<li data-start="3207" data-end="3259">
<p data-start="3209" data-end="3259">✔ CA: El mapa se actualiza en máximo 2 segundos.</p>
</li>
<li data-start="3263" data-end="3307">
<p data-start="3265" data-end="3307">✔ CA: Se resaltan ubicaciones con alarmas.</p>
</li>
</ul>
</li>
<li data-start="3309" data-end="3531">
<p data-start="3312" data-end="3416"><strong data-start="3312" data-end="3329">Como operador</strong>, quiero que las señales falsas sean filtradas, <strong data-start="3377" data-end="3413">para evitar alarmas innecesarias</strong>.</p>
<ul data-start="3420" data-end="3531">
<li data-start="3420" data-end="3472">
<p data-start="3422" data-end="3472">✔ CA: El sistema valida autenticidad de señales.</p>
</li>
<li data-start="3476" data-end="3531">
<p data-start="3478" data-end="3531">✔ CA: Alarmas ficticias no deben disparar protocolos.</p>
</li>
</ul>
</li>
<li data-start="3533" data-end="3742">
<p data-start="3536" data-end="3649"><strong data-start="3536" data-end="3558">Como administrador</strong>, quiero que las actividades de operadores sean registradas, <strong data-start="3619" data-end="3646">para fines de auditoría</strong>.</p>
<ul data-start="3653" data-end="3742">
<li data-start="3653" data-end="3693">
<p data-start="3655" data-end="3693">✔ CA: Cada acción queda en bitácora.</p>
</li>
<li data-start="3697" data-end="3742">
<p data-start="3699" data-end="3742">✔ CA: Los registros no se pueden modificar.</p>
</li>
</ul>
</li>
<li data-start="3744" data-end="3959">
<p data-start="3747" data-end="3861"><strong data-start="3747" data-end="3763">Como usuario</strong>, quiero que mis datos sean privados y confidenciales, <strong data-start="3818" data-end="3858">para evitar suplantaciones o ataques</strong>.</p>
<ul data-start="3865" data-end="3959">
<li data-start="3865" data-end="3904">
<p data-start="3867" data-end="3904">✔ CA: La información viaja cifrada.</p>
</li>
<li data-start="3908" data-end="3959">
<p data-start="3910" data-end="3959">✔ CA: Acceso controlado con autenticación segura.</p>
</li>
</ul>
</li>
<li data-start="3961" data-end="4059">
<p data-start="3965" data-end="4059"><strong data-start="3965" data-end="3982">Como analista</strong>, quiero usar analítica de datos históricos, <strong data-start="4027" data-end="4056">para predecir emergencias</strong>.</p>
</li>
</ol>
<ul data-start="4063" data-end="4168">
<li data-start="4063" data-end="4120">
<p data-start="4065" data-end="4120">✔ CA: Los modelos se ejecutan en menos de 4 segundos.</p>
</li>
<li data-start="4124" data-end="4168">
<p data-start="4126" data-end="4168">✔ CA: Solo operadores autorizados acceden.</p>
</li>
</ul>
<hr data-start="4170" data-end="4173">
<h2 data-start="4175" data-end="4228">3. Restricciones y Objetivos de Negocio/Tecnología</h2>
<h3 data-start="4230" data-end="4257">🚀 Objetivos de negocio</h3>
<ul data-start="4258" data-end="4406">
<li data-start="4258" data-end="4303">
<p data-start="4260" data-end="4303">Llegar a <strong data-start="4269" data-end="4300">30,000 clientes en 12 meses</strong>.</p>
</li>
<li data-start="4304" data-end="4345">
<p data-start="4306" data-end="4345">Expandirse a <strong data-start="4319" data-end="4342">10 países en 3 años</strong>.</p>
</li>
<li data-start="4346" data-end="4406">
<p data-start="4348" data-end="4406">Diferenciarse con servicios avanzados (IoT + analítica).</p>
</li>
</ul>
<h3 data-start="4408" data-end="4439">📌 Restricciones de negocio</h3>
<ul data-start="4440" data-end="4609">
<li data-start="4440" data-end="4488">
<p data-start="4442" data-end="4488">Equipo de desarrollo máximo: <strong data-start="4471" data-end="4485">4 personas</strong>.</p>
</li>
<li data-start="4489" data-end="4529">
<p data-start="4491" data-end="4529">Tiempo de arquitectura: <strong data-start="4515" data-end="4526">4 meses</strong>.</p>
</li>
<li data-start="4530" data-end="4569">
<p data-start="4532" data-end="4569">Tiempo de desarrollo: <strong data-start="4554" data-end="4566">12 meses</strong>.</p>
</li>
<li data-start="4570" data-end="4609">
<p data-start="4572" data-end="4609">Presupuesto limitado a este equipo.</p>
</li>
</ul>
<h3 data-start="4611" data-end="4644">⚙️ Restricciones tecnológicas</h3>
<ul data-start="4645" data-end="4832">
<li data-start="4645" data-end="4684">
<p data-start="4647" data-end="4684">Lenguaje de desarrollo: <strong data-start="4671" data-end="4681">Python</strong>.</p>
</li>
<li data-start="4685" data-end="4717">
<p data-start="4687" data-end="4717">IDE: <strong data-start="4692" data-end="4714">Visual Studio Code</strong>.</p>
</li>
<li data-start="4718" data-end="4752">
<p data-start="4720" data-end="4752">Base de datos: <strong data-start="4735" data-end="4749">PostgreSQL</strong>.</p>
</li>
<li data-start="4753" data-end="4832">
<p data-start="4755" data-end="4832">Arquitectura debe soportar <strong data-start="4782" data-end="4829">altos volúmenes de señales y disponibilidad</strong>.</p>
</li>
</ul>
<hr data-start="4834" data-end="4837">
<h2 data-start="4839" data-end="4884">4. Atributos de calidad (derivados de RNF)</h2>
<ul data-start="4886" data-end="5345">
<li data-start="4886" data-end="4938">
<p data-start="4888" data-end="4938"><strong data-start="4888" data-end="4906">Disponibilidad</strong>: 99.95% central de monitoreo.</p>
</li>
<li data-start="4939" data-end="5032">
<p data-start="4941" data-end="4959"><strong data-start="4941" data-end="4956">Rendimiento</strong>:</p>
<ul data-start="4962" data-end="5032">
<li data-start="4962" data-end="4989">
<p data-start="4964" data-end="4989">Procesar señal en &lt; 2s.</p>
</li>
<li data-start="4992" data-end="5011">
<p data-start="4994" data-end="5011">Consultas &lt; 2s.</p>
</li>
<li data-start="5014" data-end="5032">
<p data-start="5016" data-end="5032">Reportes &lt; 3s.</p>
</li>
</ul>
</li>
<li data-start="5033" data-end="5090">
<p data-start="5035" data-end="5090"><strong data-start="5035" data-end="5052">Escalabilidad</strong>: soportar hasta 50,000 señales/min.</p>
</li>
<li data-start="5091" data-end="5148">
<p data-start="5093" data-end="5148"><strong data-start="5093" data-end="5106">Seguridad</strong>: privacidad absoluta y no suplantación.</p>
</li>
<li data-start="5149" data-end="5207">
<p data-start="5151" data-end="5207"><strong data-start="5151" data-end="5169">Mantenibilidad</strong>: cambios tecnológicos &lt; 20h/hombre.</p>
</li>
<li data-start="5208" data-end="5272">
<p data-start="5210" data-end="5272"><strong data-start="5210" data-end="5226">Portabilidad</strong>: soportar múltiples países en &lt; 40h/hombre.</p>
</li>
<li data-start="5273" data-end="5345">
<p data-start="5275" data-end="5345"><strong data-start="5275" data-end="5292">Auditabilidad</strong>: trazabilidad de todas las acciones de operadores.</p>
</li>
</ul>
<hr data-start="5347" data-end="5350">
<h2 data-start="5352" data-end="5409">5. ASR (Requisitos Arquitectónicamente Significativos)</h2>
<ol data-start="5411" data-end="5764">
<li data-start="5411" data-end="5445">
<p data-start="5414" data-end="5445">Alta disponibilidad (99.95%).</p>
</li>
<li data-start="5446" data-end="5497">
<p data-start="5449" data-end="5497">Tiempo de procesamiento de señal &lt; 2 segundos.</p>
</li>
<li data-start="5498" data-end="5553">
<p data-start="5501" data-end="5553">Capacidad de soportar hasta 50,000 señales/minuto.</p>
</li>
<li data-start="5554" data-end="5621">
<p data-start="5557" data-end="5621">Seguridad y confidencialidad de datos (evitar suplantaciones).</p>
</li>
<li data-start="5622" data-end="5674">
<p data-start="5625" data-end="5674">Escalabilidad para múltiples países y usuarios.</p>
</li>
<li data-start="5675" data-end="5720">
<p data-start="5678" data-end="5720">Trazabilidad total (logs de operadores).</p>
</li>
<li data-start="5721" data-end="5764">
<p data-start="5724" data-end="5764">Integración con sensores heterogéneos.</p>
</li>
</ol>
<hr data-start="5766" data-end="5769">
<h2 data-start="5771" data-end="5820">6. Priorización de ASR (Escenarios de calidad)</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
ASR | Escenario de Calidad | Prioridad
-- | -- | --
Alta disponibilidad | La central debe estar disponible 7x24x365 con 99.95% uptime | ⭐⭐⭐⭐⭐
Rendimiento | Procesar señal en < 2 segundos | ⭐⭐⭐⭐⭐
Escalabilidad | Soportar 50,000 señales/min en picos | ⭐⭐⭐⭐
Seguridad | Datos cifrados y autenticación robusta | ⭐⭐⭐⭐⭐
Mantenibilidad | Cambios en sensores en < 20h/hombre | ⭐⭐⭐
Portabilidad | Inclusión de nuevos países en < 40h/hombre | ⭐⭐⭐
Auditabilidad | Registro inalterable de actividades | ⭐⭐⭐⭐
</ol>
<h3 data-start="1250" data-end="1291">7. Vistas de Arquitectura</h3>


🔹 Vista de Contexto
graph TD
  U[Usuario] -->|App Móvil / Web| S[Sistema Central ABC]
  O[Operadores Central] --> S
  S --> DB[(Base de Datos PostgreSQL)]
  S --> Sensores[Dispositivos IoT (Sensores)]
  S --> Ext[Servicios Externos (Policía, Bomberos, Familias)]

🔹 Vista Funcional
graph TD
  subgraph Cliente
    A[App Web/Móvil]
    B[Botón de Pánico]
  end

  subgraph Sistema Central
    M[Módulo Reglas de Monitoreo]
    N[Gestión de Eventos]
    R[Generación de Reportes]
    L[Logs y Auditoría]
    An[Analítica de Datos]
  end

  subgraph Infraestructura
    DB[(PostgreSQL)]
    Sensores[IoT: Alarmas, Humedad, CO2, etc.]
  end

  A --> M
  B --> N
  M --> N
  N --> R
  N --> L
  N --> An
  N --> DB
  Sensores --> N


</div></div><!--EndFragment--> 
</body>
</html>
