## Modelo de Dominio

<img width="1004" height="498" alt="image" src="https://github.com/user-attachments/assets/230c3e97-5a69-4016-86c9-6a0aec7b15e4" />

[Editar diagrama](https://drive.google.com/file/d/1iNe9kW6m870USyMXjmlMktukvh5kyugM/view?usp=sharing)

No se identificó un Domain Service necesario en este modelo inicial.

**Invariantes**
1. Solo el propietario puede modificar su despensa. Toda operacion sobre Pantry o PantryItem debe validar que la ID del usuario que la ejecuta coincida con Pantry.OwnerId.
2. Un PantryItem no existe fuera de su Pantry. Se crea y se elimina siempre a traves del aggregate root, si se elimina la Pantry se eliminan sus items.
3. Pantry.Name no puede estar vacío y es único por propietario. Un mismo OwnerId no puede tener dos despensas con el mismo nombre.
4. Quantity.Value no puede ser negativo.
5. Si Quantity.Unit es "Ud.", Quantity.Value debe ser un entero.

[Volver al inicio](https://github.com/DS26-moreno-iribarren-gallegos/SmartPantry/wiki)