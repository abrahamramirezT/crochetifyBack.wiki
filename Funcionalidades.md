### **¡Bienvenido a la wiki de crochetifyBack!**
# User
* registro de usuario (post) -U
  1. name
  2. password
  3. email
  4. status por defecto  true

* actualizar usuario (put) -U
  1. id
  2. name
  3. image

* actualizar status(put) -A
  1. id

* obtener usuario por id (put) -U
  1. id

* obtener todos los usuarios(get) -A
* registrar stock (post) -A
  1. color
  2. quantity
  3. status defecto true
  4. price
  5. image
  6. producto_id


* actualizar sotck por id (put) -A
  1. id
  2. quantity
  3. price


* obtener stock(get) -A
  1. id

* obtener stocks (get) -A


> por producto de stock no se pueden repetir colores
> cambiar status a false cuando la cantidad llegue a 0
> no se puede descontar menos de la cantidad de stock
> retornar stock con sus productos


# category
* registrar categoria (post) -A
  1. name
  2. status por defecto  true

* actualizar status  (put) -A
  1. id
  2. status

* obtener categoria por id (get) -A
  1. id

* obtener categorias (get) -A


# Product
* registrar producto (post) -A
  1. name
  2. description

* actualizar producto (put) -A
  1. id
  2. name
  3. description

* obtener producto por id (get) -A
  1. id

* obtener productos(get) -A

> Al obtener productos debe retornar sus categorias

# Direction
* registrar dirección (post) -A
  1. direction
  2. phone
  3. default_direction por defecto false
  4. user_id

* editar dirección (put) -A
  1. id
  2. direction
  3. phone

* cambiar dirección predeterminada (put) -A
  1. id
  2. default_direction

> cuando se cambie el **default_direction**  se deben cambiar la dirección predeterminada antigua a false
>  la dirección  por default no se puede eliminar

# command_product
# Paymen
# Shipment


***

1. status va en intersección de categoria y productos
2. status del producto no existe, se elimina interseccion de producto a stock y agregar precio al stock
3. command agregar campo de direccion




