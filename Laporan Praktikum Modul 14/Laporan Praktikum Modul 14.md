# <h1 align="center">Laporan Praktikum Modul 14 - Implementasi Graph Tak Berarah Berbasis Multi Linked List serta Penelusuran DFS dan BFS

## Dasar teori
Graph adalah struktur data yang terdiri dari simpul (*node*) dan sisi (*edge*) untuk menggambarkan hubungan antarobjek, dan pada *graph* tak berarah relasinya berlaku dua arah (Cormen et al., 2022; Rosen, 2019). Dalam C++, representasi *adjacency list* atau *multi linked list* lebih hemat memori untuk *graph* yang jarang terhubung, serta memudahkan pemisahan kode modular lewat file header (`.h`), implementasi (`.cpp`), dan `main` (Goodrich, Tamassia, & Goldwasser, 2014; Stroustrup, 2013).

Untuk menelusuri *graph* tanpa terjebak siklus, dipakai penanda kunjungan (`visited`) bersama dua algoritma utama: **DFS** yang menelusuri sedalam mungkin memakai *stack* (LIFO) dan **BFS** yang menelusuri lapis demi lapis memakai *queue* (FIFO) (Cormen et al., 2022; Malik, 2018).

<br>

# Guided
### graph.cpp
```
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```
File `graph.cpp` ini mengimplementasikan seluruh operasi *Undirected Graph* yang dideklarasikan di `graph.h`, dengan setiap simpul menyimpan daftar sisi keluar (*adjacency list*). Di dalamnya mencakup inisialisasi graf kosong (`CreateGraph`), alokasi node dan edge (`AlokasiNode`, `AlokasiEdge`), penambahan node di akhir (`InsertNode`), pencarian node (`FindNode`), penghubungan dua arah antar-node (`ConnectNode`), pemutusan satu arah (`DisconnectNode`), penghapusan node beserta sisi masuk, sisi keluar, dan keterhubungannya di list utama (`DeleteNode`), pencetakan adjacency list (`PrintInfoGraph`), reset status kunjungan (`ResetVisited`), serta penelusuran *Breadth-First Search* berbasis `queue` (`PrintBFS`) dan *Depth-First Search* berbasis `stack` (`PrintDFS`).

### graph.h
```
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode First;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```
File header `graph.h` ini mendefinisikan tipe data dan daftar fungsi untuk struktur *Undirected Graph* berbasis *Adjacency List* dengan *header guard* agar tidak dimuat berulang kali. Di dalamnya disusun tipe `infoGraph` (`char`), pointer `adrNode` dan `adrEdge`, struktur simpul `ElmNode` (memuat `info`, penanda `visited`, `firstEdge`, dan `Next`), struktur sisi `ElmEdge` (memuat `Node` tujuan dan `Next`), serta struktur `Graph` dengan pointer `First`, diikuti prototipe fungsi inisialisasi (`CreateGraph`), alokasi (`AlokasiNode`, `AlokasiEdge`), penyisipan dan pencarian simpul (`InsertNode`, `FindNode`), pengelolaan relasi (`ConnectNode`, `DisconnectNode`, `DeleteNode`), pencetakan (`PrintInfoGraph`), reset kunjungan (`ResetVisited`), serta penelusuran `PrintBFS` dan `PrintDFS`.

### main.cpp
```
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
File `main.cpp` ini menjalankan skenario uji coba *Undirected Graph* dari `graph.h` dan `graph.cpp` dengan membuat graf `G`, menyisipkan simpul `A` hingga `F`, serta menghubungkannya melalui `ConnectNode`. Program kemudian menampilkan representasi *adjacency list* (`PrintInfoGraph`) dan hasil penelusuran `PrintBFS` serta `PrintDFS` dari simpul `A`, lalu menghapus simpul `E` lewat `DeleteNode`, memverifikasi penghapusannya dengan `FindNode`, dan mencetak ulang *adjacency list* beserta hasil traversal `BFS` dan `DFS` setelah perubahan.

<br>

# Unguided
##### 1. Buatlah ADT Graph tidak berarah file “graph.h”:
```
Type infoGraph: char 
Type adrNode : pointer to ElmNode 
Type adrEdge : pointer to ElmNode 
Type ElmNode  < 
    info : infoGraph 
    visited : integer 
    firstEdge : adrEdge 
    Next : adrNode 
> 
Type ElmEdge  < 
    Node : adrNode 
    Next : adrEdge 
> 
Type Graph  < 
    first : adrNode 
> 
procedure CreateGraph (input/output G : Graph) 
procedure InsertNode (input/output G : Graph,  
    input X : infotype) 
procedure ConnectNode (input/output N1, N2 : adrNode) 
procedure PrintInfoGraph (input G : Graph) 
```
##### Buatlah implementasi ADT Graph pada file “graph.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”. 
![Soal 1](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/fccf4f3da5b822139ac7db032ce9af435740c876/Laporan%20Praktikum%20Modul%2014/Soal%201.png)

##### 2. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintDFS (Graph G, adrNode N);
##### 3. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintBFS (Graph G, adrNode N);

### graphunguided.cpp
```
#include "graphunguided.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AllocateNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AllocateEdge(adrNode N) {
    adrEdge P = new ElmEdge;
    P->Node = N;
    P->Next = NULL;
    return P;
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

void InsertNode(Graph &G, infoGraph X) {
    if (FindNode(G, X) != NULL) {
        return;
    }
    adrNode P = AllocateNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

bool EdgeExists(adrNode N1, adrNode N2) {
    adrEdge E = N1->firstEdge;
    while (E != NULL) {
        if (E->Node == N2) {
            return true;
        }
        E = E->Next;
    }
    return false;
}

void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 != NULL && N2 != NULL) {
        if (!EdgeExists(N1, N2)) {
            adrEdge E1 = AllocateEdge(N2);
            E1->Next = N1->firstEdge;
            N1->firstEdge = E1;
        }
        if (!EdgeExists(N2, N1)) {
            adrEdge E2 = AllocateEdge(N1);
            E2->Next = N2->firstEdge;
            N2->firstEdge = E2;
        }
    }
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << "Node " << P->info << " : ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

void ResetVisited(Graph &G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL) {
        cout << "Node tidak ditemukan." << endl;
        return;
    }
    ResetVisited(G);
    stack<adrNode> S;
    S.push(N);

    while (!S.empty()) {
        adrNode X = S.top();
        S.pop();

        if (X->visited == 0) {
            X->visited = 1;
            cout << X->info << " ";

            adrEdge E = X->firstEdge;
            while (E != NULL) {
                if (E->Node->visited == 0) {
                    S.push(E->Node);
                }
                E = E->Next;
            }
        }
    }
    cout << endl;
}

void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        cout << "Node tidak ditemukan." << endl;
        return;
    }
    ResetVisited(G);
    queue<adrNode> Q;
    Q.push(N);

    while (!Q.empty()) {
        adrNode X = Q.front();
        Q.pop();

        if (X->visited == 0) {
            X->visited = 1;
            cout << X->info << " ";

            adrEdge E = X->firstEdge;
            while (E != NULL) {
                if (E->Node->visited == 0) {
                    Q.push(E->Node);
                }
                E = E->Next;
            }
        }
    }
    cout << endl;
}
```
Kode ini mengimplementasikan graf tak berarah berbasis *multi linked list* di C++, di mana setiap node menyimpan daftar tetangganya dan bisa dicegah duplikat saat menambah node maupun edge dua arah. Fungsi-fungsi utamanya mengurus pembuatan graf, alokasi memori, pencarian, pencetakan adjacency list, reset status kunjungan, serta penelusuran DFS (pakai *stack*) dan BFS (pakai *queue*) agar graf bisa ditelusuri ulang dengan aman.

### graphunguided.h
```
#ifndef GRAPHUNGUIDED_H_INCLUDED
#define GRAPHUNGUIDED_H_INCLUDED

#include <iostream>
#include <queue>
#include <stack>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AllocateNode(infoGraph X);
adrEdge AllocateEdge(adrNode N);
adrNode FindNode(Graph G, infoGraph X);
void InsertNode(Graph &G, infoGraph X);
bool EdgeExists(adrNode N1, adrNode N2);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif
```
File header `graphunguided.h` ini mendefinisikan kontrak ADT graf tak berarah berbasis *multi linked list* menggunakan *header guard* (`GRAPHUNGUIDED_H_INCLUDED`) agar tidak terjadi duplikasi saat di-`#include`. Di dalamnya ditetapkan tipe data utama—`infoGraph` (`char`), pointer node (`adrNode`), pointer edge (`adrEdge`), serta struktur `ElmNode` (menyimpan info, status `visited`, daftar edge, dan pointer node berikutnya), `ElmEdge` (tujuan dan edge berikutnya), dan `Graph` (pointer awal `first`) beserta deklarasi fungsi untuk inisialisasi, alokasi, pencarian, penyisipan node/edge, pencetakan adjacency list, reset kunjungan, dan penelusuran DFS/BFS.

### main_unguided.cpp
```
#include "graphunguided.h"

int main() {
    Graph G;
    CreateGraph(G);

    int jumlahNode, jumlahEdge;
    cout << "Jumlah node: ";
    cin >> jumlahNode;

    for (int i = 0; i < jumlahNode; i++) {
        infoGraph X;
        cout << "Info node ke-" << (i + 1) << ": ";
        cin >> X;
        InsertNode(G, X);
    }

    cout << "Jumlah edge: ";
    cin >> jumlahEdge;

    for (int i = 0; i < jumlahEdge; i++) {
        infoGraph u, v;
        cout << "Edge ke-" << (i + 1) << " (node1 node2): ";
        cin >> u >> v;
        adrNode N1 = FindNode(G, u);
        adrNode N2 = FindNode(G, v);
        if (N1 != NULL && N2 != NULL) {
            ConnectNode(N1, N2);
        } else {
            cout << "Salah satu node tidak valid." << endl;
        }
    }

    cout << "\n=== Adjacency List Graph ===" << endl;
    PrintInfoGraph(G);

    infoGraph startNode;
    cout << "\nNode awal penelusuran: ";
    cin >> startNode;

    adrNode start = FindNode(G, startNode);
    cout << "DFS: ";
    PrintDFS(G, start);

    cout << "BFS: ";
    PrintBFS(G, start);

    return 0;
}
```
File `main` ini berfungsi sebagai program utama interaktif yang memakai ADT dari `graphunguided.h` untuk membangun graf tak berarah dan menelusurinya. Alurnya dimulai dari menginisialisasi `Graph G` (`CreateGraph`), membaca jumlah serta info tiap node lalu memasukkannya ke graf (`InsertNode`), membaca jumlah serta pasangan edge lalu menghubungkan dua node yang valid (`ConnectNode`), menampilkan daftar ketetanggaan (`PrintInfoGraph`), dan terakhir meminta node awal untuk mencetak hasil penelusuran `PrintDFS` serta `PrintBFS`.

### Output Unguided
![Output](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/060ec40bed4a72a860a46337e0c210616c25f054/Laporan%20Praktikum%20Modul%2014/Output.png)

Gambar `Output` menampilkan hasil eksekusi `graphunguided.exe` untuk graf tak berarah berisi 10 node (`A, B, G, F, H, K, L, M, N, P`) dan 10 edge (`A-B`, `A-G`, `B-F`, `B-H`, `G-K`, `G-L`, `F-M`, `H-N`, `K-P`, `L-P`) yang berhasil terhubung dua arah dalam *adjacency list* (dengan urutan tetangga terbalik karena *insert first*), lalu ditelusuri dari node awal `A` sehingga seluruh node terjangkau dengan urutan DFS `A B F M H N G K P L` dan BFS `A G B L K H F P N M`.

<br>

# Kesimpulan
Berdasarkan praktikum **Modul 14 Graph** yang telah dilakukan, dapat disimpulkan bahwa struktur data *graph* (himpunan *node*/*vertex* dan *edge*) dapat diimplementasikan secara dinamis menggunakan *multi linked list* berbasis pointer dalam bahasa C++, di mana setiap *node* induk menyimpan informasi dan status kunjungan (`visited`) serta daftar *edge* ke *node* tetangganya. Pada implementasi *undirected graph* (`graphunguided.h`, `graphunguided.cpp`, dan `main_unguided.cpp`), operasi penambahan *node*, penghubungan *edge* dua arah dengan pencegahan duplikasi, serta pencetakan *adjacency list* berjalan dengan baik. Selain itu, penggunaan struktur data *stack* pada metode *Depth First Search* (DFS) dan *queue* pada metode *Breadth First Search* (BFS) memungkinkan seluruh *node* dalam *graph* ditelusuri secara akurat sesuai keterhubungannya, seperti terbukti pada hasil uji 10 *node* dan 10 *edge* yang berhasil menghasilkan urutan DFS `A B F M H N G K P L` dan BFS `A G B L K H F P N M`.

<br>

# Referensi
1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
2. Goodrich, M. T., Tamassia, R., & Goldwasser, M. H. (2014). *Data Structures and Algorithms in C++* (2nd ed.). Wiley.
3. Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Cengage Learning.
4. Rosen, K. H. (2019). *Discrete Mathematics and Its Applications* (8th ed.). McGraw-Hill.
5. Stroustrup, B. (2013). *The C++ Programming Language* (4th ed.). Addison-Wesley.