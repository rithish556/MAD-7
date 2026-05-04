package com.example.sqlitecrud

import android.content.ContentValues
import android.content.Context
import android.database.Cursor
import android.database.sqlite.SQLiteDatabase
import android.database.sqlite.SQLiteOpenHelper

class DatabaseHelper(context: Context) :
    SQLiteOpenHelper(context, DATABASE_NAME, null, DATABASE_VERSION) {

    companion object {
        private const val DATABASE_NAME = "StudentDB"
        private const val DATABASE_VERSION = 1
        private const val TABLE_NAME = "students"
        private const val COLUMN_ID = "id"
        private const val COLUMN_NAME = "name"
        private const val COLUMN_AGE = "age"
    }

    override fun onCreate(db: SQLiteDatabase?) {
        val createTable = ("CREATE TABLE $TABLE_NAME (" +
                "$COLUMN_ID INTEGER PRIMARY KEY AUTOINCREMENT," +
                "$COLUMN_NAME TEXT," +
                "$COLUMN_AGE INTEGER)")
        db?.execSQL(createTable)
    }

    override fun onUpgrade(db: SQLiteDatabase?, oldVersion: Int, newVersion: Int) {
        db?.execSQL("DROP TABLE IF EXISTS $TABLE_NAME")
        onCreate(db)
    }

    // CREATE
    fun insertStudent(name: String, age: Int): Boolean {
        val db = this.writableDatabase
        val values = ContentValues()
        values.put(COLUMN_NAME, name)
        values.put(COLUMN_AGE, age)
        val result = db.insert(TABLE_NAME, null, values)
        return result != -1L
    }

    // READ
    fun getAllStudents(): Cursor {
        val db = this.readableDatabase
        return db.rawQuery("SELECT * FROM $TABLE_NAME", null)
    }

    // UPDATE
    fun updateStudent(id: Int, name: String, age: Int): Boolean {
        val db = this.writableDatabase
        val values = ContentValues()
        values.put(COLUMN_NAME, name)
        values.put(COLUMN_AGE, age)
        val result = db.update(TABLE_NAME, values, "$COLUMN_ID=?", arrayOf(id.toString()))
        return result > 0
    }

    // DELETE
    fun deleteStudent(id: Int): Boolean {
        val db = this.writableDatabase
        val result = db.delete(TABLE_NAME, "$COLUMN_ID=?", arrayOf(id.toString()))
        return result > 0
    }
}
MAIN ACTIVITY

package com.example.sqlitecrud

import android.database.Cursor
import android.os.Bundle
import android.widget.*
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private lateinit var dbHelper: DatabaseHelper
    private lateinit var nameInput: EditText
    private lateinit var ageInput: EditText
    private lateinit var idInput: EditText
    private lateinit var insertBtn: Button
    private lateinit var updateBtn: Button
    private lateinit var deleteBtn: Button
    private lateinit var viewBtn: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        dbHelper = DatabaseHelper(this)

        nameInput = findViewById(R.id.nameInput)
        ageInput = findViewById(R.id.ageInput)
        idInput = findViewById(R.id.idInput)
        insertBtn = findViewById(R.id.insertBtn)
        updateBtn = findViewById(R.id.updateBtn)
        deleteBtn = findViewById(R.id.deleteBtn)
        viewBtn = findViewById(R.id.viewBtn)

        insertBtn.setOnClickListener {
            val name = nameInput.text.toString()
            val age = ageInput.text.toString().toIntOrNull() ?: 0
            val success = dbHelper.insertStudent(name, age)
            showMessage(if (success) "Inserted Successfully" else "Insert Failed")
        }

        updateBtn.setOnClickListener {
            val id = idInput.text.toString().toIntOrNull() ?: -1
            val name = nameInput.text.toString()
            val age = ageInput.text.toString().toIntOrNull() ?: 0
            val success = dbHelper.updateStudent(id, name, age)
            showMessage(if (success) "Updated Successfully" else "Update Failed")
        }

        deleteBtn.setOnClickListener {
            val id = idInput.text.toString().toIntOrNull() ?: -1
            val success = dbHelper.deleteStudent(id)
            showMessage(if (success) "Deleted Successfully" else "Delete Failed")
        }

        viewBtn.setOnClickListener {
            val cursor: Cursor = dbHelper.getAllStudents()
            if (cursor.count == 0) {
                showMessage("No records found")
                return@setOnClickListener
            }
            val buffer = StringBuffer()
            while (cursor.moveToNext()) {
                buffer.append("ID: ${cursor.getInt(0)}\n")
                buffer.append("Name: ${cursor.getString(1)}\n")
                buffer.append("Age: ${cursor.getInt(2)}\n\n")
            }
            showMessage(buffer.toString())
        }
    }

    private fun showMessage(message: String) {
        AlertDialog.Builder(this)
            .setTitle("SQLite CRUD Result")
            .setMessage(message)
            .setPositiveButton("OK", null)
            .show()
    }
}

XML

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText
        android:id="@+id/idInput"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter ID (for update/delete)" />

    <EditText
        android:id="@+id/nameInput"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Name" />

    <EditText
        android:id="@+id/ageInput"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Age"
        android:inputType="number" />

    <Button
        android:id="@+id/insertBtn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Insert" />

    <Button
        android:id="@+id/updateBtn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Update" />

    <Button
        android:id="@+id/deleteBtn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Delete" />

    <Button
        android:id="@+id/viewBtn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="View All" />
</LinearLayout>
