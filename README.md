# Assignment
const express = require('express');
const app = express();

app.set('view engine', 'ejs');
app.use(express.urlencoded({ extended: true }));

const SPRING_API_URL = 'http://localhost:8080/api/offices';

// Display all offices & handle search by name or number
app.get('/offices', async (req, res) => {
  const search = (req.query.search || '').toLowerCase().trim();
  
  try {
    const response = await fetch(SPRING_API_URL);
    let offices = await response.json();

    if (search) {
      offices = offices.filter(o =>
        (o.officeName && o.officeName.toLowerCase().includes(search)) ||
        (o.officeNumber && o.officeNumber.toString().toLowerCase().includes(search))
      );
    }

    res.render('offices', { offices, search: req.query.search || '' });
  } catch (err) {
    res.status(500).send('Error connecting to backend service.');
  }
});

// Handle Delete action
app.post('/offices/delete/:id', async (req, res) => {
  try {
    await fetch(`${SPRING_API_URL}/${req.params.id}`, { method: 'DELETE' });
    res.redirect('/offices');
  } catch (err) {
    res.status(500).send('Failed to delete office.');
  }
});

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Available Offices</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 2rem; }
    .search-box { margin-bottom: 1rem; }
    table { width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid #ddd; padding: 10px; text-align: left; }
    th { background-color: #f4f4f4; }
    .btn-delete { background: #dc3545; color: #fff; border: none; padding: 5px 10px; cursor: pointer; }
    .btn-update { background: #6c757d; color: #fff; border: none; padding: 5px 10px; cursor: not-allowed; }
  </style>
</head>
<body>

  <h2>Available Offices</h2>

  <!-- Search Form -->
  <form class="search-box" method="GET" action="/offices">
    <input type="text" name="search" placeholder="Search by office name or number..." value="<%= search %>">
    <button type="submit">Search</button>
    <% if (search) { %>
      <a href="/offices">Clear</a>
    <% } %>
  </form>

  <!-- Offices Table -->
  <table>
    <thead>
      <tr>
        <th>Office Number</th>
        <th>Office Name</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <% if (offices.length === 0) { %>
        <tr>
          <td colspan="3">No offices found.</td>
        </tr>
      <% } else { %>
        <% offices.forEach(office => { %>
          <tr>
            <td><%= office.officeNumber %></td>
            <td><%= office.officeName %></td>
            <td>
              <!-- Update Button (Placeholder for next class) -->
              <button type="button" class="btn-update" disabled title="Covered in next class">Update</button>

              <!-- Delete Button -->
              <form action="/offices/delete/<%= office.id %>" method="POST" style="display:inline;" onsubmit="return confirm('Delete this office?');">
                <button type="submit" class="btn-delete">Delete</button>
              </form>
            </td>
          </tr>
        <% }) %>
      <% } %>
    </tbody>
  </table>

</body>
</html>


app.listen(3000, () => console.log('Node.js server running on http://localhost:3000'));
