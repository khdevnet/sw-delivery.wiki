Requirements
1. After order creation, order became available in Delivery component. 
2. Admin can view list of orders
3. Delivery Truck take order in progress and shipping code attached to order
4. Shipping code send to Checkout system and update order, the status of the order change to shipping
5. Customer can view his order status in his account
6. Customer can view the shipping status in Delivery component on page with map

Tech requirements
1. The delivery component will use nodejs for backend and rectjs for frontend.
2. Data store in the mongodb.
3. Communication between checkout and delivery system will  use gRPC for immediate synchronization
4. Communication between delivery system frontend and backend will be done using websockets (socket.io)
5. Communication between a delivery truck and delivery system will be done using gRPC.