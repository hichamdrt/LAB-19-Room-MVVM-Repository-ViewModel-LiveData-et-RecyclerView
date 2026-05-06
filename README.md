# 📚 LAB 19 – Room, MVVM, Repository, ViewModel, LiveData & RecyclerView

---

## 📖 Présentation

Ce laboratoire met en place une application Android complète utilisant :

- ✅ Room (base de données locale)
- ✅ Architecture MVVM
- ✅ Repository Pattern
- ✅ ViewModel
- ✅ LiveData
- ✅ RecyclerView
<img width="379" height="790" alt="image" src="https://github.com/user-attachments/assets/e1fe8776-405e-4a9c-a85d-3e755e2d0464" />
<img width="377" height="768" alt="image" src="https://github.com/user-attachments/assets/7c95afa1-e291-4e29-987f-1423dce62b6c" />
<img width="344" height="596" alt="image" src="https://github.com/user-attachments/assets/a7ffdf4a-bf61-4efc-83f3-3dcc7075ea2b" />
Apres la suppression
<img width="367" height="659" alt="image" src="https://github.com/user-attachments/assets/50579ef4-8d7d-42dc-b268-7f88f5e7a2d7" />

L’objectif est de comprendre comment construire une architecture moderne, propre et maintenable en Android.

---

# 🎯 Objectifs pédagogiques

À la fin de ce laboratoire, vous serez capable de :

- Comprendre l’architecture MVVM
- Implémenter Room avec Entity, DAO et Database
- Mettre en place un Repository
- Utiliser ViewModel pour survivre aux rotations
- Observer des données avec LiveData
- Afficher des données dynamiques avec RecyclerView
- Respecter les bonnes pratiques Android modernes

---

# 🏗 Architecture globale (MVVM)

```
UI (MainActivity + Adapter)
        ↓
ViewModel
        ↓
Repository
        ↓
Room Database
        ↓
SQLite
```

---

# 📂 Structure du projet

```
com.example.roommvvmdemo
│
├── data
│   ├── local
│   │   ├── Note.java          (Entity)
│   │   ├── NoteDao.java       (DAO)
│   │   └── NoteDatabase.java  (Database)
│   │
│   └── NoteRepository.java    (Repository)
│
├── ui
│   ├── MainActivity.java
│   ├── NoteAdapter.java
│   └── note_item.xml
│
└── viewmodel
    └── NoteViewModel.java
```

---

# ✅ 1️⃣ Entity (Note.java)

```java
@Entity(tableName = "notes_table")
public class Note {
    @PrimaryKey(autoGenerate = true)
    private int id;
    private String title;
    private String description;
}
```

🔹 `@Entity` → crée la table  
🔹 `@PrimaryKey` → clé primaire auto-incrémentée  

---

# ✅ 2️⃣ DAO (NoteDao.java)

```java
@Dao
public interface NoteDao {

    @Insert
    void insert(Note note);

    @Delete
    void delete(Note note);

    @Query("DELETE FROM notes_table")
    void deleteAllNotes();

    @Query("SELECT * FROM notes_table ORDER BY id DESC")
    LiveData<List<Note>> getAllNotes();
}
```

🔹 DAO = accès aux données  
🔹 Retourne `LiveData<List<Note>>`  

---

# ✅ 3️⃣ Database (NoteDatabase.java)

```java
@Database(entities = {Note.class}, version = 1, exportSchema = false)
public abstract class NoteDatabase extends RoomDatabase {
    public abstract NoteDao noteDao();
}
```

🔹 Singleton  
🔹 Thread-safe  

---

# ✅ 4️⃣ Repository

```java
public class NoteRepository {

    private final NoteDao noteDao;
    private final LiveData<List<Note>> allNotes;

    public NoteRepository(Application application) {
        NoteDatabase database = NoteDatabase.getInstance(application);
        noteDao = database.noteDao();
        allNotes = noteDao.getAllNotes();
    }
}
```

🔹 Sépare la logique d’accès aux données  
🔹 Permet évolution vers API distante  

---

# ✅ 5️⃣ ViewModel

```java
public class NoteViewModel extends AndroidViewModel {

    private final NoteRepository repository;
    private final LiveData<List<Note>> allNotes;

    public LiveData<List<Note>> getAllNotes() {
        return allNotes;
    }
}
```

🔹 Survit à la rotation  
🔹 Ne contient pas de référence à l’Activity  

---

# ✅ 6️⃣ RecyclerView + Adapter

RecyclerView affiche les notes :

```java
noteViewModel.getAllNotes().observe(this, notes -> {
    adapter.setNotes(notes);
});
```

🔹 Mise à jour automatique  
🔹 Architecture réactive  

---

# 🧪 Tests réalisés

## ✅ Test 1 – Insertion

Ajouter 3 notes.

✔ Les notes apparaissent immédiatement.

---

## ✅ Test 2 – Suppression individuelle

Long click sur une note.

✔ La note disparaît immédiatement.

---

## ✅ Test 3 – Persistance

Fermer l’application → rouvrir.

✔ Les notes sont toujours présentes.

---

## ✅ Test 4 – Rotation écran

Ajouter une note → tourner écran.

✔ La liste reste intacte.

---

## ✅ Test 5 – Suppression globale

Cliquer sur "SUPPRIMER TOUTES LES NOTES".

✔ Liste vide instantanément.

---

# 🔐 Dépendances utilisées

```gradle
implementation("androidx.room:room-runtime:2.6.1")
annotationProcessor("androidx.room:room-compiler:2.6.1")
implementation("androidx.lifecycle:lifecycle-viewmodel:2.10.0")
implementation("androidx.lifecycle:lifecycle-livedata:2.10.0")
implementation("androidx.recyclerview:recyclerview:1.3.2")
```

---

# 🧠 Concepts clés maîtrisés

| Concept | Rôle |
|---------|------|
| Room | Base de données locale |
| DAO | Accès aux données |
| Repository | Abstraction des données |
| ViewModel | Survie à la rotation |
| LiveData | Données observables |
| RecyclerView | Liste performante |

---

# 🚀 Pourquoi MVVM est important ?

- Séparation claire des responsabilités
- Code plus maintenable
- Testabilité améliorée
- Évolutivité (API distante possible)
- Architecture professionnelle

---

# ✅ Résultat final

✔ Application stable  
✔ Architecture propre  
✔ Persistance locale  
✔ Gestion correcte du cycle de vie  
✔ Mise à jour UI automatique  

---

# 👨‍💻 Auteur

Projet réalisé dans le cadre du module :

**Programmation Mobile – Android avec Java**

Année universitaire 2025–2026

---

# 🎯 Conclusion

Ce laboratoire est une base fondamentale pour :

- Applications professionnelles Android
- Applications offline-first
- Applications avec synchronisation distante
- Architecture propre et maintenable

Room + MVVM + LiveData représentent aujourd’hui le standard moderne Android.
