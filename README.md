# Jujutsu Fluxo v2.0.0

Plugin Paper server-side. Agachar + botão direito alterna o Fluxo de Energia.

- Energia: 100/100.
- Consumo: 5 pontos por segundo.
- Recuperação automática: 1 ponto por segundo enquanto desligado.
- HUD: título "ENERGIA AMALDIÇOADA" e subtítulo com valor atual/máximo, barra e estado.
- Aura: partículas azul/ciano discretas concentradas na região da mão direita; sem partículas pretas.

## Compilar

Requer JDK 25 e Gradle:

```bash
gradle clean build
```

O JAR será criado em `build/libs/JujutsuFluxo-2.0.0.jar`.

A compilação requer acesso ao repositório Maven do Paper para baixar a API declarada em `build.gradle`.
