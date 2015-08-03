#Important!
When you work with this package, all your entities *MUST* have the *protected $fillable* implemented.


##ServiceAbstract
All services you create extends this class. Its responsible for the application rules. Here you will save using transactions, here you will put your conditionals and loop structures. The service abstract offer to you some methods you can use or rewrite.

### create(array $data)
Create an entity using the array. It runs under a transaction and returns the created entity.

### update(array $data, $id)
Update an entity using the array and the $id parameter. It runs under a transaction and returns nothing, but throws an exception when things going wrong.

### destroy($id)
Delete the entity of given id. It runs under a transaction and returns nothing, but throws an exception when things going wrong.

### getRepository()
Returns the repository used by this service. You don't need to get the repository, you can execute its method directly on the service, because the ServiceAbstract implements the __call method, allowing you to use the PHP Magic Methods.

### Magic Methods
You can call any method from your repository directly on your service. This way:

```php
$myService->methodFromRepository(); //this will work
```

##RepositoryAbstract
The RepositoryAbstract is the class your repositories will extend. You can use or override any method documented here.
This class is responsible for data access and manipulation. The repository should not implement application logic, and transactions. This must have only data access logic and manipulation.
For instance, in my database I have a table called Client, and my application only need the active clients, so I could rewrite my all() method or paginate() method, to implement a where clausule to return only the clients with status true.

###findByCriteria(Criteria $criteria)
Implements a where clausule according to $criteria parameter. This should be used like this:

```php
$myRepository->findByCriteria($myCriteria)->paginate(10); //or:
$myService->findByCriteria($myCriteria)->paginate(10);
//This package brings you a native criteria. Its called FindUsingLikeCriteria. You can use it as an easy way to search entities using a string. Like this:

public function search(Request $request){
    return $this->clientService->findByCriteria(new FindUsingLikeCriteria($request->get('search')))->paginate(10);
}
```

###pushCriteria(Criteria $criteria)
Put a criteria on the stack. When you call paginate or all method, the repository will execute all the criterias on the stack. For instance, lets make a method wich find clients by query and brings only the active ones:

```php
public function search(Request $request){
    return $this->clientService
    ->pushCriteria(new ActiveClientCriteria())
    ->pushCriteria(new FindUsingLikeCriteria($request->get('search'))
    ->paginate(10);
}
```

###create(array $data)
Create an entity using the $data parameter. It doesn't runs under a transaction and throws an Exception when things going wrong.
You can override it to implement your custom *data manipulation* logic, but not your application logic. For instance, if I must split a string into pieces before save it on the database, I could override this method and put this logic here. Like this:

```php
class TelephoneRepository extends RepositoryAbstract{

/** @Override **/
    public function create(array $data){
        $areaCode = explode("(", $data['telephoneNumber'])[1];
        $areaCode = explode(")", $areaCode)[0];
        $data['telephoneAreaCode'] = $areaCode;
        return parent::create($data); //remember to use the create of parent class.
    }
}
```

###update(array $data, $id)
Update the entity using the $data and $id parameter. It doesn't run under a transaction and throws an exception when things going wrong.

###delete($id)
Delete the entity using its id. It doesn't run under a transaction and throws an exception when things going wrong.


###find($id, array $columns = ['*'])
Returns an entity (model) using its id.


###findBy(array $fields, array $columns = ['*'])
Returns a QueryBuilder representing a collection of entity wich matches the $fields parameter. Example:

```php
$clients = $clientService->findBy(['clientStatus' => true, 'clientCountry' => 'US'])->paginate(10); 
```

###Magic Methods
The repository abstract implements the __call method wich allows you to use the PHP magic methods. Any entity method can be called using its repository. For instance:

```php
$clientService->getRepository()->methodFromEntity(); //it will work!
$clientService->methodFromEntity(); //it will work!
```