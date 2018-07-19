Welcome to the Ants wiki!
This contains detailed information about the REST End Points for Order, Customer and Product Management.

GET APIs

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>URL</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Path Parameters</b></th>
    <th class="tg-yw4l"><b>Response</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/customers</td>
    <td class="tg-yw4l">Get all the customers</td>
    <td class="tg-yw4l">NA</td>
    <td class="tg-yw4l">A list of customers</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/products</td>
    <td class="tg-yw4l">Get all the products</td>
    <td class="tg-yw4l">NA</td>
    <td class="tg-yw4l">A list of products</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/orders</td>
    <td class="tg-yw4l">Get all the orders from all the customer</td>
    <td class="tg-yw4l">NA</td>
    <td class="tg-yw4l">A list of orders</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/ordersByCustomerId/:customerId</td>
    <td class="tg-yw4l">Get all the orders from a given customer</td>
    <td class="tg-yw4l">customerId</td>
    <td class="tg-yw4l">A list of orders for a given customer</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/itemCount</td>
    <td class="tg-yw4l">Get a list with all the item names and how many times they have been ordered</td>
    <td class="tg-yw4l">NA</td>
    <td class="tg-yw4l">A list of item names with respective order count</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/customerItems/:product_id</td>
    <td class="tg-yw4l">Get all customers that bought a certain item</td>
    <td class="tg-yw4l">product_id</td>
    <td class="tg-yw4l">A list of customers with the number of times an item is ordered</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/getMoneyByCustomer/:customer_id</td>
    <td class="tg-yw4l">Get the amount of money paid by a customer</td>
    <td class="tg-yw4l">product_id</td>
    <td class="tg-yw4l">An aggregated sum of all the orders placed by a customer</td>
  </tr>
</table>

POST APIs

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>URL</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Request Body</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/customer</td>
    <td class="tg-yw4l">Create a new customer</td>
    <td class="tg-yw4l">{ firstName, lastName, address }</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/createOrder</td>
    <td class="tg-yw4l">Create a new order</td>
    <td class="tg-yw4l">{ customer_id, product_id, currency }</td>
  </tr>
</table>

PATCH APIS

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>URL</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Path Parameters</b></th>
    <th class="tg-yw4l"><b>Request Body</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/editOrder/:order_id</td>
    <td class="tg-yw4l">Edit an order</td>
    <td class="tg-yw4l">order_id</td>
    <td class="tg-yw4l">{ customer_id, product_id, currency }</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/customer/:_id</td>
    <td class="tg-yw4l">Edit a customer</td>
    <td class="tg-yw4l">customer_id</td>
    <td class="tg-yw4l">{ firstName, lastName, address }</td>
  </tr>
</table>

DELETE APIs

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>URL</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Path Parameters</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/order/:order_id</td>
    <td class="tg-yw4l">Delete an order</td>
    <td class="tg-yw4l">order_id</td>
  </tr>
  <tr>
    <td class="tg-yw4l">/api/customer/:_id</td>
    <td class="tg-yw4l">Delete a customer</td>
    <td class="tg-yw4l">customer_id</td>
  </tr>
</table>