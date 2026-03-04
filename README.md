# Parcial1_CN


## Paso a paso sobre la resolución del parcial

### 1. Preparación del entorno
```bash
# Clonar el repositorio base
git clone https://github.com/omondragon/microWebAppParcial.git
cd microWebAppParcial
```

### 2. Adaptar el microservicio de productos (`microProducts`)

#### 2.1 Crear base de datos propia
```bash
mkdir -p microProducts/db
cat > microProducts/db/db.py << 'EOF'
from flask_sqlalchemy import SQLAlchemy
db = SQLAlchemy()
EOF
```

#### 2.2 Modificar el modelo de productos
Editar `microProducts/products/models/product_model.py`:
```python
from db.db import db

class Products(db.Model):
    __tablename__ = 'products'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    description = db.Column(db.String(255))
    price = db.Column(db.Float, nullable=False)
    quantity = db.Column(db.Integer, default=0)
```

#### 2.3 Modificar el controlador
Editar `microProducts/products/controllers/product_controller.py`:
```python
from products.models.product_model import Products
from db.db import db
# ... resto igual
```

#### 2.4 Crear `views.py` con espera activa
Reemplazar `microProducts/views.py` con:
```python
import sys, os
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from flask import Flask
import time
from sqlalchemy import create_engine, text
from sqlalchemy.exc import OperationalError
from products.controllers.product_controller import product_controller
from db.db import db
from flask_cors import CORS
from flask_consulate import Consul

app = Flask(__name__)
CORS(app, supports_credentials=True)
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv('DATABASE_URL', 'mysql+pymysql://root:root@db_productos:3306/productos')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

def wait_for_db():
    db_url = app.config['SQLALCHEMY_DATABASE_URI']
    retries = 30
    while retries > 0:
        try:
            engine = create_engine(db_url)
            with engine.connect() as conn:
                print("✅ Conexión a BD establecida")
                return
        except OperationalError:
            print(f"⏳ Esperando BD... ({retries})")
            retries -= 1
            time.sleep(5)
    print("❌ No se pudo conectar")
    exit(1)

wait_for_db()
db.init_app(app)

@app.route('/healthcheck')
def health_check():
    try:
        db.session.execute(text('SELECT 1'))
        return '', 200
    except:
        return '', 500

# Consul comentado por ahora
# consul = Consul(app=app)
# consul.register_service(...)

app.register_blueprint(product_controller)

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(host='0.0.0.0', port=5003, debug=True)
```

#### 2.5 Crear `requirements.txt`
```bash
cat > microProducts/requirements.txt << 'EOF'
Flask
Flask-SQLAlchemy
Flask-CORS
PyMySQL
cryptography
flask-consulate
EOF
```

#### 2.6 Crear `Dockerfile`
```bash
cat > microProducts/Dockerfile << 'EOF'
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONUNBUFFERED=1
EXPOSE 5003
CMD ["python", "views.py"]
EOF
```

### 3. Implementar microservicio de órdenes (`microOrders`)

#### 3.1 Crear estructura de directorios
```bash
cd microOrders
mkdir -p orders/controllers orders/models db
```

#### 3.2 Crear `db/db.py`
```bash
cat > db/db.py << 'EOF'
from flask_sqlalchemy import SQLAlchemy
db = SQLAlchemy()
EOF
```

#### 3.3 Crear modelos
```bash
cat > orders/models/order_model.py << 'EOF'
from db.db import db
from datetime import datetime

class Order(db.Model):
    __tablename__ = 'orders'
    id = db.Column(db.Integer, primary_key=True)
    user_name = db.Column(db.String(100), nullable=False)
    user_email = db.Column(db.String(100), nullable=False)
    total = db.Column(db.Float, nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    items = db.relationship('OrderItem', backref='order', lazy=True, cascade='all, delete-orphan')

class OrderItem(db.Model):
    __tablename__ = 'order_items'
    id = db.Column(db.Integer, primary_key=True)
    order_id = db.Column(db.Integer, db.ForeignKey('orders.id'), nullable=False)
    product_id = db.Column(db.Integer, nullable=False)
    quantity = db.Column(db.Integer, nullable=False)
    price = db.Column(db.Float, nullable=False)
EOF
```

#### 3.4 Crear controlador
```bash
cat > orders/controllers/order_controller.py << 'EOF'
from flask import Blueprint, request, jsonify, session
from orders.models.order_model import db, Order, OrderItem
import requests
import os

order_controller = Blueprint('order_controller', __name__)
PRODUCT_SERVICE_URL = os.getenv('PRODUCT_SERVICE_URL', 'http://productos:5003')

@order_controller.route('/api/orders', methods=['GET'])
def get_all_orders():
    orders = Order.query.all()
    return jsonify([{
        'id': o.id, 'user_name': o.user_name, 'user_email': o.user_email,
        'total': o.total, 'created_at': o.created_at,
        'items': [{'product_id': i.product_id, 'quantity': i.quantity, 'price': i.price} for i in o.items]
    } for o in orders]), 200

@order_controller.route('/api/orders/<int:order_id>', methods=['GET'])
def get_order(order_id):
    order = Order.query.get(order_id)
    if not order:
        return jsonify({'message': 'Orden no encontrada'}), 404
    return jsonify({
        'id': order.id, 'user_name': order.user_name, 'user_email': order.user_email,
        'total': order.total, 'created_at': order.created_at,
        'items': [{'product_id': i.product_id, 'quantity': i.quantity, 'price': i.price} for i in order.items]
    }), 200

@order_controller.route('/api/orders', methods=['POST'])
def create_order():
    data = request.get_json()
    user_name = session.get('username') or data.get('user', {}).get('name')
    user_email = session.get('email') or data.get('user', {}).get('email')
    if not user_name or not user_email:
        return jsonify({'message': 'Usuario inválido'}), 400

    products = data.get('products')
    if not products or not isinstance(products, list):
        return jsonify({'message': 'Productos inválidos'}), 400

    total = 0.0
    items_to_create = []

    for item in products:
        prod_id = item.get('product_id') or item.get('id')
        quantity = item.get('quantity', 1)
        if not prod_id or quantity <= 0:
            return jsonify({'message': 'Datos de producto inválidos'}), 400

        try:
            resp = requests.get(f"{PRODUCT_SERVICE_URL}/api/products/{prod_id}")
            if resp.status_code == 404:
                return jsonify({'message': f'Producto {prod_id} no existe'}), 404
            if resp.status_code != 200:
                return jsonify({'message': 'Error al consultar producto'}), 500
            product = resp.json()
        except requests.exceptions.RequestException:
            return jsonify({'message': 'Error de conexión con productos'}), 500

        if product['quantity'] < quantity:
            return jsonify({'message': f'Stock insuficiente para producto {prod_id}'}), 409

        price = product['price']
        total += price * quantity
        items_to_create.append({'product_id': prod_id, 'quantity': quantity, 'price': price})

        # Actualizar stock
        new_stock = product['quantity'] - quantity
        try:
            requests.put(f"{PRODUCT_SERVICE_URL}/api/products/{prod_id}", json={'quantity': new_stock})
        except:
            return jsonify({'message': 'Error al actualizar stock'}), 500

    order = Order(user_name=user_name, user_email=user_email, total=total)
    db.session.add(order)
    db.session.flush()
    for it in items_to_create:
        db.session.add(OrderItem(order_id=order.id, **it))
    db.session.commit()
    return jsonify({'message': 'Orden creada', 'order_id': order.id}), 201
EOF
```

#### 3.5 Crear `views.py` con espera activa
```bash
cat > views.py << 'EOF'
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))

from flask import Flask
import time
from sqlalchemy import create_engine, text
from sqlalchemy.exc import OperationalError
from orders.controllers.order_controller import order_controller
from db.db import db
from flask_cors import CORS
from flask_consulate import Consul

app = Flask(__name__)
app.config['SECRET_KEY'] = 'clave-secreta'
CORS(app, supports_credentials=True)
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv('DATABASE_URL', 'mysql+pymysql://root:root@db_ordenes:3306/ordenes')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

def wait_for_db():
    db_url = app.config['SQLALCHEMY_DATABASE_URI']
    retries = 30
    while retries > 0:
        try:
            engine = create_engine(db_url)
            with engine.connect():
                print("✅ Conexión a BD establecida")
                return
        except OperationalError:
            print(f"⏳ Esperando BD... ({retries})")
            retries -= 1
            time.sleep(5)
    print("❌ No se pudo conectar")
    exit(1)

wait_for_db()
db.init_app(app)

@app.route('/healthcheck')
def health_check():
    try:
        db.session.execute(text('SELECT 1'))
        return '', 200
    except:
        return '', 500

consul = Consul(app=app)
consul.register_service(...)

app.register_blueprint(order_controller)

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(host='0.0.0.0', port=5004, debug=True)
EOF
```

#### 3.6 Crear `requirements.txt`
```bash
cat > requirements.txt << 'EOF'
Flask
Flask-SQLAlchemy
Flask-CORS
PyMySQL
requests
cryptography
flask-consulate
EOF
```

#### 3.7 Crear `Dockerfile`
```bash
cat > Dockerfile << 'EOF'
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONUNBUFFERED=1
EXPOSE 5004
CMD ["python", "views.py"]
EOF
```

### 4. Ajustar microservicio de usuarios (`microUsers`)

#### 4.1 Modificar `users/views.py` con espera activa y puerto 5002
```bash
cat > microUsers/users/views.py << 'EOF'
import sys, os
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from flask import Flask
from users.controllers.user_controller import user_controller
from db.db import db
from flask_cors import CORS
from sqlalchemy import create_engine, text
from sqlalchemy.exc import OperationalError
import time

app = Flask(__name__)
app.secret_key = 'secret123'
CORS(app, supports_credentials=True)
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv('DATABASE_URL', 'mysql+pymysql://root:root@db_usuarios:3306/usuarios')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

def wait_for_db():
    db_url = app.config['SQLALCHEMY_DATABASE_URI']
    retries = 30
    while retries > 0:
        try:
            engine = create_engine(db_url)
            with engine.connect():
                print("✅ Conexión a BD establecida")
                return
        except OperationalError:
            print(f"⏳ Esperando BD... ({retries})")
            retries -= 1
            time.sleep(5)
    print("❌ No se pudo conectar")
    exit(1)

wait_for_db()
db.init_app(app)

@app.route('/healthcheck')
def health_check():
    try:
        db.session.execute(text('SELECT 1'))
        return '', 200
    except:
        return '', 500

app.register_blueprint(user_controller)

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(host='0.0.0.0', port=5002, debug=True)
EOF
```

#### 4.2 Asegurar `requirements.txt`
```bash
cat > microUsers/requirements.txt << 'EOF'
Flask
Flask-SQLAlchemy
Flask-CORS
PyMySQL
cryptography
flask-consulate
EOF
```

#### 4.3 Verificar `Dockerfile`
```bash
cat > microUsers/Dockerfile << 'EOF'
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONUNBUFFERED=1
EXPOSE 5002
CMD ["python", "users/views.py"]
EOF
```

### 5. Configurar `docker-compose.yml` en la raíz

```bash
cd ~/microWebAppParcial
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  db_usuarios:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: usuarios
    ports:
      - "3307:3306"
    volumes:
      - usuarios_data:/var/lib/mysql
    networks:
      - micro-red

  usuarios:
    build: ./microUsers
    ports:
      - "5002:5002"
    depends_on:
      - db_usuarios
    environment:
      DATABASE_URL: mysql+pymysql://root:root@db_usuarios:3306/usuarios
    networks:
      - micro-red

  db_productos:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: productos
    ports:
      - "3308:3306"
    volumes:
      - productos_data:/var/lib/mysql
    networks:
      - micro-red

  productos:
    build: ./microProducts
    ports:
      - "5003:5003"
    depends_on:
      - db_productos
    environment:
      DATABASE_URL: mysql+pymysql://root:root@db_productos:3306/productos
    networks:
      - micro-red

  db_ordenes:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: ordenes
    ports:
      - "3309:3306"
    volumes:
      - ordenes_data:/var/lib/mysql
    networks:
      - micro-red

  ordenes:
    build: ./microOrders
    ports:
      - "5004:5004"
    depends_on:
      - db_ordenes
      - productos
    environment:
      DATABASE_URL: mysql+pymysql://root:root@db_ordenes:3306/ordenes
      PRODUCT_SERVICE_URL: http://productos:5003
    networks:
      - micro-red

  frontend:
    build: ./frontend
    ports:
      - "5001:5001"
    depends_on:
      - usuarios
      - productos
      - ordenes
    networks:
      - micro-red

networks:
  micro-red:
    driver: bridge

volumes:
  usuarios_data:
  productos_data:
  ordenes_data:
EOF
```

### 6. Construir y levantar todo

```bash
docker compose down -v   
docker compose up -d --build
```

### 7. Verificar el funcionamiento

```bash
docker compose ps
# Todos los contenedores deben estar "Up"

curl http://localhost:5002/api/users      # []
curl http://localhost:5003/api/products    # []
curl http://localhost:5004/api/orders      # []
```



# Pruebas con Curl

### 1. Crear un usuario
```bash
curl -X POST http://localhost:5002/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Juan Pérez",
    "email": "juan@example.com",
    "username": "juanperez",
    "password": "123456"
  }'
```


### 2. Crear algunos productos
```bash
curl -X POST http://localhost:5003/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "price": 1200.50,
    "quantity": 10
  }'

curl -X POST http://localhost:5003/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mouse",
    "price": 25.99,
    "quantity": 50
  }'

curl -X POST http://localhost:5003/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Teclado",
    "price": 45.00,
    "quantity": 30
  }'
```


### 3. Verificar los productos creados
```bash
curl http://localhost:5003/api/products
```


### 4. Crear una orden (usando los IDs de los productos)


```bash
curl -X POST http://localhost:5004/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "name": "Juan Pérez",
      "email": "juan@example.com"
    },
    "products": [
      {"product_id": 1, "quantity": 2},
      {"product_id": 2, "quantity": 1}
    ]
  }'

### 5. Verificar las órdenes

curl http://localhost:5004/api/orders
```

# Configurar Consul


## Paso a paso para implementar Consul 

### 1. Agregar el servicio Consul al `docker-compose.yml`



```yaml
  consul:
    image: consul:1.15
    ports:
      - "8500:8500"   # UI y API
      - "8600:8600/udp" # DNS
    command: agent -server -bootstrap-expect=1 -ui -client=0.0.0.0 -bind=0.0.0.0
    networks:
      - micro-red
```


### 2. Configurar cada microservicio para registrarse en Consul

#### 2.1 Productos (`~/microProducts/views.py`)



```python
# Configuración de Consul
app.config['CONSUL_HOST'] = 'consul'
app.config['CONSUL_PORT'] = 8500

# Registro del servicio
consul = Consul(app=app)
consul.register_service(
    name='service-products',
    interval='10s',
    tags=['api', 'products'],
    port=5003,
    httpcheck='http://productos:5003/healthcheck'  
)
```

#### 2.2 Órdenes (`~/microOrders/views.py`)



```python
app.config['CONSUL_HOST'] = 'consul'
app.config['CONSUL_PORT'] = 8500

consul = Consul(app=app)
consul.register_service(
    name='service-orders',
    interval='10s',
    tags=['api', 'orders'],
    port=5004,
    httpcheck='http://ordenes:5004/healthcheck'
)
```

#### 2.3 Usuarios (`~/microUsers/users/views.py`)


```python
from flask_consulate import Consul

app.config['CONSUL_HOST'] = 'consul'
app.config['CONSUL_PORT'] = 8500

consul = Consul(app=app)
consul.register_service(
    name='service-users',
    interval='10s',
    tags=['api', 'users'],
    port=5002,
    httpcheck='http://usuarios:5002/healthcheck'
)
```

### 3. Modificar el servicio de órdenes para descubrir productos dinámicamente


```python
import os
import requests

def get_product_service_url():
    """Consulta a Consul la dirección del servicio de productos."""
    consul_host = os.getenv('CONSUL_HOST', 'consul')
    consul_port = os.getenv('CONSUL_PORT', '8500')
    try:
        resp = requests.get(f'http://{consul_host}:{consul_port}/v1/health/service/service-products?passing')
        if resp.status_code == 200:
            services = resp.json()
            if services:
                service = services[0]
                address = service['Service']['Address'] or service['Node']['Address']
                port = service['Service']['Port']
                return f"http://{address}:{port}"
    except Exception as e:
        print(f"Error consultando Consul: {e}")
    # Fallback
    return os.getenv('PRODUCT_SERVICE_URL', 'http://productos:5003')
```


### 4. Añadir variables de entorno para Consul en `docker-compose.yml`

En cada servicio (`usuarios`, `productos`, `ordenes`), agregamos:

```yaml
    environment:
      - CONSUL_HOST=consul
      - CONSUL_PORT=8500
```

Por ejemplo:

```yaml
  productos:
    ...
    environment:
      DATABASE_URL: mysql+pymysql://root:root@db_productos:3306/productos
      CONSUL_HOST: consul
      CONSUL_PORT: 8500
```

### 5. Reconstruir y levantar los servicios

```bash
cd ~/microWebAppParcial
docker compose down
docker compose up -d --build
```


