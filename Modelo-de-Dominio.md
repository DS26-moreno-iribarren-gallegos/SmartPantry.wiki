## Modelo de Dominio

<img width="996" height="638" alt="image" src="https://github.com/user-attachments/assets/390b072b-6344-4ce5-aee0-df80e3373aa1" />

[Editar diagrama](https://drive.google.com/file/d/1iNe9kW6m870USyMXjmlMktukvh5kyugM/view?usp=sharing)

No se identificó un Domain Service necesario en este modelo inicial.

**Invariantes**
1. Solo el propietario puede modificar su despensa. Toda operacion sobre Pantry o PantryItem debe validar que el usuario que la ejecuta coincida con Pantry.ownerId.
2. Un PantryItem no existe fuera de su Pantry. Se crea y se elimina siempre a traves del aggregate root, si se elimina la Pantry se eliminan sus items.
3. Pantry.name no puede estar vacio y es unico por propietario. Un mismo ownerId no puede tener dos despensas con el mismo nombre.

[Volver al inicio](https://github.com/DS26-moreno-iribarren-gallegos/SmartPantry/wiki)