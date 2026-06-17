# changzhanrong
# Install required packages
!pip install -q flask pytest matplotlib

# ------------------------------
# 1. Write the Flask API to app.py
# ------------------------------
app_code = '''
from flask import Flask, request, jsonify

app = Flask(__name__)

# In-memory "database"
books = []
next_id = 1

@app.route('/books', methods=['GET'])
def get_all_books():
    return jsonify(books), 200

@app.route('/books/<int:book_id>', methods=['GET'])
def get_book(book_id):
    book = next((b for b in books if b['id'] == book_id), None)
    if book is None:
        return jsonify({"error": "Book not found"}), 404
    return jsonify(book), 200

@app.route('/books', methods=['POST'])
def create_book():
    global next_id
    data = request.get_json()

    # Validation
    if not data or 'title' not in data or 'author' not in data:
        return jsonify({"error": "title and author are required"}), 400
    if not isinstance(data['title'], str) or len(data['title'].strip()) == 0:
        return jsonify({"error": "title must be a non-empty string"}), 400
    if not isinstance(data['author'], str) or len(data['author'].strip()) == 0:
        return jsonify({"error": "author must be a non-empty string"}), 400
    if 'year' in data and not isinstance(data['year'], int):
        return jsonify({"error": "year must be an integer"}), 400

    new_book = {
        "id": next_id,
        "title": data['title'],
        "author": data['author'],
        "year": data.get('year')
    }
    books.append(new_book)
    next_id += 1
    return jsonify(new_book), 201

@app.route('/books/<int:book_id>', methods=['PUT'])
def update_book(book_id):
    book = next((b for b in books if b['id'] == book_id), None)
    if book is None:
        return jsonify({"error": "Book not found"}), 404

    data = request.get_json()
    if 'title' in data:
        if not isinstance(data['title'], str) or len(data['title'].strip()) == 0:
            return jsonify({"error": "title must be a non-empty string"}), 400
        book['title'] = data['title']
    if 'author' in data:
        if not isinstance(data['author'], str) or len(data['author'].strip()) == 0:
            return jsonify({"error": "author must be a non-empty string"}), 400
        book['author'] = data['author']
    if 'year' in data:
        if not isinstance(data['year'], int):
            return jsonify({"error": "year must be an integer"}), 400
        book['year'] = data['year']

    return jsonify(book), 200

@app.route('/books/<int:book_id>', methods=['DELETE'])
def delete_book(book_id):
    global books
    book = next((b for b in books if b['id'] == book_id), None)
    if book is None:
        return jsonify({"error": "Book not found"}), 404
    books = [b for b in books if b['id'] != book_id]
    return "", 204

if __name__ == '__main__':
    app.run(debug=False)
'''

with open("app.py", "w") as f:
    f.write(app_code)

# ------------------------------
# 2. Write the test suite to test_app.py (14 test cases)
# ------------------------------
test_code = '''
import pytest
from app import app, books, next_id as global_next_id

@pytest.fixture(autouse=True)
def reset_state():
    # Clear data before every test to avoid interference
    global books, global_next_id
    books.clear()
    global_next_id = 1
    yield

@pytest.fixture
def client():
    app.config['TESTING'] = True
    with app.test_client() as c:
        yield c

# 1. Valid book creation
def test_create_book_valid(client):
    resp = client.post('/books', json={"title": "The Great Gatsby", "author": "F. Scott Fitzgerald", "year": 1925})
    assert resp.status_code == 201
    data = resp.get_json()
    assert data['id'] == 1
    assert data['title'] == "The Great Gatsby"

# 2. Missing title
def test_create_book_missing_title(client):
    resp = client.post('/books', json={"author": "No Author", "year": 2000})
    assert resp.status_code == 400

# 3. Empty title
def test_create_book_empty_title(client):
    resp = client.post('/books', json={"title": "", "author": "Valid Author"})
    assert resp.status_code == 400

# 4. Year is not integer
def test_create_book_year_not_int(client):
    resp = client.post('/books', json={"title": "Book", "author": "A", "year": "1999"})
    assert resp.status_code == 400

# 5. Get all books when empty
def test_get_all_books_empty(client):
    resp = client.get('/books')
    assert resp.status_code == 200
    assert len(resp.get_json()) == 0

# 6. Get all books with data
def test_get_all_books_with_data(client):
    client.post('/books', json={"title": "Book1", "author": "Author1"})
    client.post('/books', json={"title": "Book2", "author": "Author2"})
    resp = client.get('/books')
    assert resp.status_code == 200
    assert len(resp.get_json()) == 2

# 7. Get single book found
def test_get_single_book_found(client):
    client.post('/books', json={"title": "Book1", "author": "Author1"})
    resp = client.get('/books/1')
    assert resp.status_code == 200
    assert resp.get_json()['title'] == "Book1"

# 8. Get single book not found
def test_get_single_book_not_found(client):
    resp = client.get('/books/999')
    assert resp.status_code == 404

# 9. Update book valid
def test_update_book_valid(client):
    client.post('/books', json={"title": "Old Title", "author": "Old Author"})
    resp = client.put('/books/1', json={"title": "New Title", "year": 2000})
    assert resp.status_code == 200
    data = resp.get_json()
    assert data['title'] == "New Title"
    assert data['year'] == 2000

# 10. Update book with missing/invalid fields
def test_update_book_missing_fields(client):
    client.post('/books', json={"title": "Old Title", "author": "Old Author"})
    resp = client.put('/books/1', json={"title": ""})
    assert resp.status_code == 400

# 11. Update non-existent book
def test_update_book_not_found(client):
    resp = client.put('/books/999', json={"title": "No Book"})
    assert resp.status_code == 404

# 12. Delete book success
def test_delete_book_success(client):
    client.post('/books', json={"title": "To Delete", "author": "Me"})
    resp = client.delete('/books/1')
    assert resp.status_code == 204

# 13. Delete non-existent book
def test_delete_book_not_found(client):
    resp = client.delete('/books/999')
    assert resp.status_code == 404

# 14. Delete then verify all books
def test_delete_then_get_all(client):
    client.post('/books', json={"title": "Keep", "author": "A"})
    client.post('/books', json={"title": "Delete", "author": "B"})
    client.delete('/books/2')
    resp = client.get('/books')
    assert len(resp.get_json()) == 1
'''

with open("test_app.py", "w") as f:
    f.write(test_code)

# ------------------------------
# 3. Run pytest with verbose output (just like your screenshot)
# ------------------------------
!pytest -v test_app.py

# ------------------------------
# 4. Generate test result chart
# ------------------------------
import matplotlib.pyplot as plt
import subprocess
import re

result = subprocess.run(['pytest', 'test_app.py', '-v'], capture_output=True, text=True)
stdout = result.stdout

passed = len(re.findall(r'PASSED', stdout))
failed = len(re.findall(r'FAILED', stdout))

plt.figure(figsize=(6, 4))
plt.bar(['Passed', 'Failed'], [passed, failed], color=['#2ecc71', '#e74c3c'])
plt.title('Book Catalog API Test Results')
plt.ylabel('Number of Tests')
for i, v in enumerate([passed, failed]):
    plt.text(i, v, str(v), ha='center', va='bottom')
plt.tight_layout()
plt.show()
