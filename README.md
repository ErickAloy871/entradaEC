# EntradaEC
Proyecto didáctico local de venta simulada de entradas para eventos en Ecuador.
Requiere Node.js 24. Desde esta carpeta ejecute npm test y npm start. Abra http://localhost:3000.
La base SQLite se crea en el primer arranque. Los precios se expresan en dólares. El cobro es simulado.

## Reproducir el recorrido desde cero
1. Cree una carpeta vacía e inicialice Git con git init -b main. Cree un README con la necesidad y registre el primer commit con git add README.md y git commit -m "Define el objetivo de EntradaEC".
2. Cree un repositorio vacío en GitHub. Ejecute git remote add origin URL_DEL_REPOSITORIO y git push -u origin main.
3. Cree el issue «Consultar eventos con cupo disponible». Ejecute git switch -c feat/catalogo. Incorpore el catálogo, revise git diff y registre el cambio con git add public y git commit -m "Muestra el catálogo de eventos".
4. Ejecute git push -u origin feat/catalogo. Abra un pull request hacia main, enlace el issue con Closes #N, revise el diff e integre la rama. Actualice su copia con git switch main y git pull --ff-only.
5. Repita el flujo para la compra, los controles automáticos y los agentes. Para recorrer el historial del ejemplo en otra carpeta use git clone ../entradaec.bundle entradaec-historial y git log --oneline --reverse.
6. Sustituya @RESPONSABLE por un usuario con acceso de escritura en CODEOWNERS. Configure en GitHub una regla sobre main que exija PR, revisión de propietarios y la comprobación pruebas.
7. El flujo de entrega publica un paquete descargable de la versión probada tras integrar en main. El despliegue en un servidor es una decisión posterior.
