# Data Structures Project

This C program simulates an anime episode management system using static stacks and queues. It defines structures for episodes (Nodo), a stack (Pilha_estatica) for tracking current anime, queues (Fila_estatica) for downloaded episodes per anime, and a collection (animes) of queues with watch counts.
Key functions include:
Stack operations: push and pop for managing anime sequence.
Queue operations: insere_fila for downloading episodes, remove_fila for watching, and print_Fila_estatica for display.
get_Fila_estatica: Retrieves or creates a queue for an anime.
comeca: Starts a new anime and sets its max episodes.
download: Adds episodes to the current anime's queue.
assiste: Watches episodes, updating counts and switching anime if needed.
animes_sobrando: Reports remaining episodes to download and watch.
