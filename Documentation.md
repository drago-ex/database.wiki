**Database connect**

- Drago\Database\Connect

Method for creating queries.
```php
$this->db
```

**MySQL**
- [Entity.php](https://github.com/drago-ex/database/blob/master/examples/Entity.php) (If you use an entity, don't forget to add extends **Drago\Database\Entity**)

**Oracle (For convert UPPER to lower keywords)**
- [EntityConverter.php](https://github.com/drago-ex/database/blob/master/examples/EntityConverter.php) (For Oracle **Drago\Database\EntityConverter**)

**Repository**
- [Repository.php](https://github.com/drago-ex/database/blob/master/tests/Database/Repository/Mysql.php)


***
**Basic methods in Repository**

The repository is Trait, so in the custom Repository you use Repository and set properties.

```php
public $table = 'table';
public $columnId = 'columnId';
```

***


**Returns all records**

```php
$this->repository->all();
```

**Search for a record by column name**

However, instead of entering the column name manually, you can use a constant from the entity.

```php
$this->repository->discover('email', 'email@email.com');
```

**Search for a record by id**

```php
$this->repository->discoverId(1);
```

**Delete a record from the database**

```php
$this->repository->eraseId(1);
```

**Return the inserted id in the table**

First I create a variable, which we assign to Repository, we execute an insert and then we can call a method to return the last id.

```php
$this->repository->put(array('column' => 'record'));
```

To update the record, we add id.

```php
$this->repository->put(array('column' => 'record'), 1);
```

**Save records by entity**

It will be ideal if I create a save method. It will take care of whether to insert or update the record.

```php
public function save(Entity $entity)
{
	return $this->put($entity->getModify(), $entity->getSampleId());
}
```

**If we use the form data, we save the records subsequently.**

```php
public function saveFormData(FormData $data)
{
	return $this->put($data->toArray(), $data->getSampleId() ?? null);
}
```

**Entity Generator**

If you want to create entities manually, you can generate them.

[https://github.com/drago-ex/generator](https://github.com/drago-ex/generator)

**Form data Generator**

[https://github.com/drago-ex/generator-form-data](https://github.com/drago-ex/generator-form-data))

**Documentation**
- [Dibi - smart database layer](https://github.com/dg/dibi)
