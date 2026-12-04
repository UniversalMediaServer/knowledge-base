# Hur man löser anslutningsproblem

Den här sidan ger lösningar på de vanligaste anslutningsproblemen som våra användare stöter på.

## UMS upptäcker renderare, men renderaren upptäcker inte UMS

Detta händer vanligtvis när din dator har mer än en aktiv nätverksanslutning (till exempel en trådbunden och en trådlös). Du kan lösa det genom att ställa in vilket nätverksgränssnitt du vill ha:

1. Öppna UMS
2. Välj fliken `Allmänna inställningar`
3. Expandera `Force-nätverk på gränssnitt:` rullgardinsmenyn och välj det gränssnitt du vill ha. Det kan finnas många alternativ i rullgardinsmenyn. Den du vill ha kommer vanligtvis att ha en IP-adress inom parentes efter namnet, till exempel:  
   ![Öppna GUI](@site/docs/guides/img/how-to-solve-connection-problems.png)