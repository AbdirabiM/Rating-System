This project is a recommendation system for items (movies, products, etc.) based on user ratings

It does the following:
1. Reads a ratings database from a CSV-like file
2. Validate it very strictly
3. Store it in memory
4. Compute item–item similarity using cosine similarity
5. Interactively recommend the k most similar items to a chosen item