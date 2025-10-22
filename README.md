from pymongo import MongoClient

# Conectar ao servidor local
client = MongoClient("mongodb://localhost:27017/")
db = client["BibliotecaSabedoriaEterna"]
livros = db["livros"]

# Inserir livro
livros.insert_one({
    "titulo": "O Nome do Vento",
    "autor": "Patrick Rothfuss",
    "ano": 2007,
    "genero": "Fantasia",
    "quantidade": 5
})
# 2. Read
for livro in livros.find({"autor": "Patrick Rothfuss"}):
    print(livro)

#3. Update 
livros.update_one({"titulo": "O Nome do Vento"}, {"$inc": {"quantidade": 3}})
# 4. Delete
livros.delete_one({"genero": "Fantasia"})

# Ler todos os livros
for livro in livros.find():
    print(livro)
