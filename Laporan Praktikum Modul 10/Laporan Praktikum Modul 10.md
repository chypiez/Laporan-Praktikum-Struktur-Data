# <h1 align="center">Laporan Praktikum Modul 10 - Implementasi Fungsi Rekursif dan Binary Search Tree (BST) Menggunakan Linked List
<p align="center">Assyifa Zahra - 109082500196 

## Dasar teori
Rekursif adalah proses subprogram yang memanggil dirinya sendiri selama kondisi pemanggilan terpenuhi dengan syarat memiliki kondisi berhenti (base case) serta langkah pemanggilan diri yang mengarah ke kondisi tersebut, sehingga memudahkan penulisan algoritma berpola berulang atau bercabang meski menambah beban memori activation record (Cormen dkk., 2022; Goodrich dkk., 2014; Modul 10, hlm. 77–78). Pada struktur data non-linear seperti tree yang terdiri atas root, parent, child, sibling, leaf, internal node, serta ukuran height atau depth Binary Search Tree (BST) mengatur node secara terurut berbasis pointer linked list dengan nilai lebih kecil di left subtree dan nilai lebih besar di right subtree (Cormen dkk., 2022; Goodrich dkk., 2014; Modul 10, hlm. 79–82, 87).

Dalam implementasi ADT BST, operasi insert menempatkan node baru sesuai perbandingan nilai, search menelusuri cabang dari root hingga menemukan data atau NULL, delete menyesuaikan struktur pada kasus leaf, satu child, maupun dua child melalui successor, dan penelusuran most-left atau most-right membantu menemukan nilai ekstrem di sisi paling kiri atau paling kanan (Cormen dkk., 2022; Goodrich dkk., 2014; Modul 10, hlm. 82–85). Selain itu, traversal Pre-Order, In-Order, dan Post-Order mengunjungi seluruh node secara sistematis, di mana In-Order pada BST menghasilkan urutan data menaik (Cormen dkk., 2022; Goodrich dkk., 2014; Modul 10, hlm. 86).

# Guided 1
### bst.cpp
```
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}

// bjorka
```
Kode ini mengimplementasikan **Binary Search Tree (BST)** di C++ untuk menyusun angka secara teratur: nilai lebih kecil ke kiri dan lebih besar ke kanan. Fitur utamanya mencakup pembuatan dan pembersihan memori pohon (`createTree`, `alokasi`, `dealokasi`, `deleteTree`), penyisipan data (`insertNode`), pencarian data beserta info *parent*, *sibling*, dan *child* (`searchByData`), serta tiga cara penelusuran (`preOrder`, `inOrder`, `postOrder`) dan penghitungan jumlah node (`size`) serta tinggi pohon (`height`).

Bagian paling krusial ada pada `deleteNode` yang menangani empat kasus penghapusan mulai dari *leaf*, satu anak, hingga dua anak dengan mengambil nilai terkecil dari cabang kanan (`mostLeft` sebagai *successor*) agar struktur BST tetap rapi. Selain itu, ada beberapa detail kecil yang perlu diperhatikan, seperti angka duplikat yang belum ditangani saat *insert*, `mostRight` yang belum terpakai, serta baris `cout << endl;` setelah `return` di `size` dan `height` yang tidak pernah dijalankan.

### bst.h
```
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
File `bst.h` ini berfungsi sebagai *header* sekaligus cetak biru struktur dan fungsi yang dipakai oleh kode implementasi sebelumnya. Di dalamnya, `Nil` didefinisikan sebagai `NULL` untuk menandai pointer kosong, sementara `struct BST` menyimpan nilai `angka` beserta pointer `left` dan `right` yang menunjuk ke anak kiri dan kanan. Tipe `node` dibuat sebagai pointer ke `struct BST`, lalu `BinTree` disamakan dengan `node` agar penulisan parameter pohon di file `.cpp` menjadi lebih ringkas.

Bagian bawahnya berisi deklarasi semua fungsi utama BST mulai dari manajemen memori (`createTree`, `alokasi`, `dealokasi`, `deleteTree`), operasi data (`insertNode`, `searchByData`, `deleteNode`), penelusuran (`preOrder`, `inOrder`, `postOrder`), hingga info pohon (`size`, `height`, `mostLeft`, `mostRight`), yang semuanya dibungkus *include guard* (`#ifndef` dan `#define`) agar tidak terjadi duplikasi saat file di *include* berkali-kali.

### main.cpp
```
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
File `main.cpp` ini berfungsi sebagai antarmuka menu interaktif berbasis konsol untuk menjalankan semua fitur BST yang sudah dibuat di `bst.h` dan file implementasinya. Program menginisialisasi `tree` kosong lewat `createTree(tree)`, lalu memakai perulangan `do-while` dan `switch-case` agar pengguna bisa berulang kali memilih operasi (dari *insert*, *delete*, *search*, *traversal*, *size*, *height*, *mostright*, *mostleft*, hingga *delete seluruh tree*) sampai memilih `0` untuk keluar.

Keunggulan utamanya terletak pada pengecekan `isEmpty(tree)` di hampir setiap menu yang membutuhkan isi pohon (seperti hapus, cari, tampilkan urutan, *mostright*, *mostleft*, dan hapus semua) sehingga program tidak mudah *crash* saat pohon masih kosong. Bagian `mostright` dan `mostleft` di sini juga akhirnya dimanfaatkan untuk menampilkan nilai terbesar dan terkecil di tree, meski masih ada satu detail kecil di `cin >> pilih` kalau pengguna tidak sengaja mengetik huruf/karakter non-angka yang bisa memicu *loop* input jika tidak ditangani.

<br>

---

# Soal Unguided
##### 1. Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file “bstree.h”: 
```
Type infotype: integer  
Type address : pointer to Node 
Type Node:  < 
    info : infotype 
    left, right : address 
> 
    function alokasi( x : infotype ) → address 
procedure insertNode( input/output root : address,  
    input x : infotype ) 
function findNode( x : infotype, root : address )→address 
procedure printInorder( input root : address )
```
##### Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp” 
```
#include <iostream> 
#include "bstree.h" 

using namespace std;  
int main() { 
    cout << "Hello World" << endl; 
    address root = Nil; 
    insertNode(root,1); 
    insertNode(root,2); 
    insertNode(root,6); 
    insertNode(root,4); 
    insertNode(root,5); 
    insertNode(root,3); 
    insertNode(root,6); 
    insertNode(root,7); 
    InOrder(root); 
    return 0; 
} 
```
![soal 1](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/700f023dea01f9afa8847d34a90abf832ab03afe/Laporan%20Praktikum%20Modul%2010/Screenshot%202026-12-07%20204624.png)

##### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut. 
- fungsi hitungJumlahNode( root:address ) : integer /* fungsi mengembalikan integer banyak node yang ada di dalam BST*/
- fungsi hitungTotalInfo( root:address, start:integer ) : integer /* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/ 
- fungsi hitungKedalaman( root:address, start:integer ) : integer /* fungsi rekursif mengembalikan integer kedalaman maksimal dari binary tree */ 
```
int main() { 
    cout << "Hello World" << endl; 
    address root = Nil; 
    insertNode(root,1); 
    insertNode(root,2); 
    insertNode(root,6); 
    insertNode(root,4); 
    insertNode(root,5); 
    insertNode(root,3); 
    insertNode(root,6); 
    insertNode(root,7); 
    InOrder(root); 
    cout<<"\n"; 
    cout<<"kedalaman : "<<hitungKedalaman(root,0)<<endl; 
    cout<<"jumlah Node : "<<hitungNode(root)<<endl; 
    cout<<"total : "<<hitungTotal(root)<<endl; 
    return 0; 
} 
```
![Soal 2](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/54e6eb9ed1af4cccbf402818459217288f7fd765/Laporan%20Praktikum%20Modul%2010/Screenshot%202026-12-07%20205732.png)

##### 3. Print tree secara pre-order dan post-order. 
![Soal 3](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/056935b18815ac989fa771a3a9e6a314ada5c8bd/Laporan%20Praktikum%20Modul%2010/Screenshot%202026-12-07%20205953.png)

# Pemograman Unguided
### bstree.h
```
#ifndef BSTREE_H
#define BSTREE_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// Fungsi tambahan untuk Latihan 2 & 3
int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start);
int hitungTotal(address root, int start = 0);
int hitungKedalaman(address root, int start);
void printPreorder(address root);
void printPostorder(address root);

#endif
```
File `bstree.h` ini adalah file *header* yang mendefinisikan struktur dasar dan daftar fungsi untuk Binary Search Tree (BST) berbasis *linked list*. Di dalamnya, `infotype` dijadikan alias untuk `int`, `address` sebagai pointer ke `struct Node`, dan `Nil` didefinisikan sebagai `NULL`, sementara tiap `Node` menyimpan `info` serta pointer `left` dan `right` yang dilindungi *include guard* (`#ifndef` dan `#define`) agar tidak terduplikasi saat di *include*.

Bagian bawahnya mendeklarasikan fungsi utama untuk membuat node dan mengelola pohon (`alokasi`, `insertNode`, `findNode`, `printInorder`), ditambah fungsi untuk menghitung jumlah node (`hitungJumlahNode` dan `hitungNode`), menjumlahkan nilai isi node (`hitungTotalInfo` dan `hitungTotal`), mencari kedalaman (`hitungKedalaman`), serta mencetak urutan traversal `printPreorder` dan `printPostorder` yang implementasinya ada di `bstree.cpp`.

### bstree.cpp
```
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // Jika x == root->info, diabaikan agar tidak ada duplikasi node
}

address findNode(infotype x, address root) {
    if (root == Nil) {
        return Nil;
    } else if (x == root->info) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << "-";
        printInorder(root->right);
    }
}

// --- Latihan 2 ---
int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int totalKiri = hitungTotalInfo(root->left, 0);
    int totalKanan = hitungTotalInfo(root->right, 0);
    return start + root->info + totalKiri + totalKanan;
}

int hitungTotal(address root, int start) {
    return hitungTotalInfo(root, start);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return 0;
    }
    int kedalamanKiri = hitungKedalaman(root->left, start + 1);
    int kedalamanKanan = hitungKedalaman(root->right, start + 1);
    int maks = (kedalamanKiri > kedalamanKanan) ? kedalamanKiri : kedalamanKanan;
    return 1 + maks;
}

// --- Latihan 3 ---
void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << "-";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << "-";
    }
}
```
File `bstree.cpp` ini mengimplementasikan seluruh fungsi Binary Search Tree (BST) yang dideklarasikan di `bstree.h`, mulai dari pembuatan node dan penyisipan (`alokasi`, `insertNode`), pencarian (`findNode`), penelusuran urutan (`printInorder`, `printPreorder`, `printPostorder`), hingga perhitungan statistik pohon (`hitungJumlahNode` beserta alias `hitungNode`, `hitungTotalInfo` beserta alias `hitungTotal`, dan `hitungKedalaman`). Seluruh logika penelusuran dan penyisipan memakai pendekatan rekursif dengan aturan nilai lebih kecil ke kiri dan lebih besar ke kanan sementara nilai yang sama persis saat `insertNode` dilewati agar tidak terjadi duplikasi.

Pada bagian perhitungan, `hitungJumlahNode` menjumlahkan seluruh node secara rekursif, `hitungTotalInfo` mengakumulasi nilai `info` dari seluruh node bersama nilai awal `start`, dan `hitungKedalaman` mencari kedalaman maksimum di antara cabang kiri dan kanan. Selain itu, ada juga `findNode` untuk mengembalikan *address* node yang dicari (atau `Nil` jika tidak ada), serta tiga fungsi cetak urutan yang menampilkan tiap `info` dipisahkan tanda `-`.

### main.cpp
```
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;

    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    cout << "InOrder   : ";
    printInorder(root);
    cout << endl;

    cout << "PreOrder  : ";
    printPreorder(root);
    cout << endl;

    cout << "PostOrder : ";
    printPostorder(root);
    cout << endl;

    cout << "kedalaman   : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah Node : " << hitungJumlahNode(root) << endl;
    cout << "total       : " << hitungTotalInfo(root, 0) << endl;

    return 0;
}
```
File `main.cpp` ini berfungsi sebagai program utama untuk menguji seluruh operasi Binary Search Tree yang dideklarasikan di `bstree.h` dan diimplementasikan di `bstree.cpp`. Setelah mencetak `"Hello World"` dan menginisialisasi `root` dengan `Nil`, program menyisipkan deretan angka (`1`, `2`, `6`, `4`, `5`, `3`, `6`, dan `7`) ke dalam pohon di mana angka `6` kedua otomatis terabaikan karena sudah ada di tree.

Selanjutnya, `main.cpp` menampilkan hasil penelusuran pohon dalam tiga urutan (`InOrder`, `PreOrder`, dan `PostOrder`) melalui `printInorder`, `printPreorder`, dan `printPostorder`. Di bagian akhir, program mencetak ringkasan informasi pohon meliputi kedalaman lewat `hitungKedalaman(root, 0)`, jumlah node lewat `hitungJumlahNode(root)`, serta total nilai isi seluruh node lewat `hitungTotalInfo(root, 0)` sebelum mengakhiri eksekusi dengan `return 0`.

### Output
![Output](https://github.com/chypiez/Laporan-Praktikum-Struktur-Data/blob/af8f1ec8144b220dcb61c748b318cbddba6ca837/Laporan%20Praktikum%20Modul%2010/Output%20Unguided.png)

<br>

## Kesimpulan
Pada praktikum ini dapat disimpulkan bahwa konsep fungsi rekursif sangat efektif digunakan dalam mengimplementasikan struktur data non-linear seperti Tree, khususnya Binary Search Tree (BST), karena pola strukturnya yang bercabang dan berulang dengan syarat adanya kondisi berhenti (base case). Melalui penerapan Abstract Data Type (ADT) menggunakan representasi linked list, setiap node dalam BST terorganisasi secara terurut dengan aturan nilai yang lebih kecil ditempatkan pada left subtree dan nilai yang lebih besar pada right subtree. Operasi-operasi dasar seperti penyisipan (insert), pencarian (search), penghapusan (delete dengan empat kondisi kasus), penelusuran (traversal secara Pre-Order, In-Order, dan Post-Order), serta perhitungan statistik pohon seperti jumlah node (size), total nilai, nilai ekstrem (most-left dan most-right), dan tinggi/kedalaman pohon (height/depth) dapat berjalan secara sistematis dan efisien sesuai aturan struktur BST.

<br>

## Referensi
1. Laboratorium Informatika Fakultas Informatika Universitas Telkom. (t.t.). Modul 10: Tree (Bagian Pertama) Diktat Praktikum Struktur Data (hlm. 77–89).

2. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). Introduction to Algorithms (4th ed.). MIT Press.

3. Goodrich, M. T., Tamassia, R., & Goldwasser, M. H. (2014). Data Structures and Algorithms in C++ (2nd ed.). John Wiley & Sons.
