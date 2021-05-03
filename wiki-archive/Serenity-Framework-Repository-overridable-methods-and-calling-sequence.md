# SAVE HANDLER 
**MySaveHandler : SaveRequestHandler<MyRow>**

Properties:

```cs
     protected static IEnumerable<ISaveBehavior> cachedBehaviors;
     protected IEnumerable<ISaveBehavior> behaviors;

     public SaveRequestHandler();

     public IDbConnection Connection { get; }
     public bool IsCreate { get; }
     public bool IsUpdate { get; }
     public TRow Old { get; protected set; }
     public TSaveRequest Request { get; protected set; }
     public TSaveResponse Response { get; protected set; }
     public TRow Row { get; protected set; }
     public IDictionary<string, object> StateBag { get; }
     public IUnitOfWork UnitOfWork { get; protected set; }

     public TSaveResponse Process(IUnitOfWork unitOfWork, TSaveRequest request, SaveRequestType requestType = SaveRequestType.Auto);
```

Calling sequence of the overiddable methods:

1. protected override IEnumerable<ISaveBehavior> **GetBehaviors()**
1. protected override void **ValidateAndClearIdField()**
1. protected override void **LoadOldEntity()** // _Loads in **base.Old** the data before modification (also in PrepareQuery))_
1. protected override SqlQuery **PrepareQuery()**
1. protected override void **ValidateRequest()**
1. protected override void **ValidatePermissions()**
1. protected override HashSet<Field> **ValidateEditable()**
1. protected override void **GetEditableFields(HashSet<Field> editable)** // Gets the only editable fields of the entity
1. protected override void **ValidateEditableFields(HashSet<Field> editable)**
1. protected override void **ValidateRequired(HashSet<Field> editableFields)**
1. protected override void **ValidateIsActive()**
1. protected override void **ValidateFieldValues()**
1. protected override void **GetRequiredFields(HashSet<Field> required, HashSet<Field> editable)** // Gets the mandatory fields and the editable fields of the entity
1. protected override void **SetInternalFields()**
1. protected override void **BeforeSave()** // Serenity.Services.ISaveRequest.Entity holds the current data
1. protected override void **ClearNonTableAssignments()**
1. protected override void **ExecuteSave()**
1. protected override void **InvalidateCacheOnCommit()**
1. protected override void **AfterSave()**
1. protected override void **HandleDisplayOrder(bool afterSave)**
1. protected override void **PerformAuditing()**
1. protected override void **OnReturn()** // Last called


# DELETE HANDLER 
**MyDeleteHandler : DeleteRequestHandler<MyRow>**

Properties:

```cs
     protected static IEnumerable<IDeleteBehavior> cachedBehaviors;
     protected IEnumerable<IDeleteBehavior> behaviors;
     protected TDeleteRequest Request;
     protected TDeleteResponse Response;
     protected TRow Row;

     public DeleteRequestHandler();

     public IDbConnection Connection { get; }
     public IDictionary<string, object> StateBag { get; }
     public IUnitOfWork UnitOfWork { get; protected set; }

     public TDeleteResponse Process(IUnitOfWork unitOfWork, TDeleteRequest request);
```

Calling sequence of the overiddable methods:

1. protected override IEnumerable<IDeleteBehavior> **GetBehaviors()**
1. protected override void **ValidatePermissions()**
1. protected override void **LoadEntity()**
1. protected override void **PrepareQuery(SqlQuery query)**
1. protected override void **ValidateRequest()**
1. protected override void **OnBeforeDelete()**
1. protected override void **ExecuteDelete()**
1. protected override void **InvalidateCacheOnCommit()**
1. protected override void **OnAfterDelete()**
1. protected override void **DoAudit()**
1. protected override void **OnReturn()**  // Last called


# RETRIEVE HANDLER 
**MyRetrieveHandler : RetrieveRequestHandler<MyRow>**

Properties:

```cs
    protected static IEnumerable<IRetrieveBehavior> cachedBehaviors;
    protected IEnumerable<IRetrieveBehavior> behaviors;
    protected TRetrieveRequest Request;
    protected TRetrieveResponse Response;
    protected TRow Row;

    public RetrieveRequestHandler();

    public IDbConnection Connection { get; }
    public SqlQuery Query { get; }
    public IDictionary<string, object> StateBag { get; }

    public TRetrieveResponse Process(IDbConnection connection, TRetrieveRequest request);
```

Calling sequence of the overiddable methods:

1. protected override IEnumerable<IRetrieveBehavior> **GetBehaviors()**
1. protected override void **ValidateRequest()**
1. protected override void **ValidatePermissions()**
1. protected override SqlQuery **CreateQuery()**
1. protected override void **PrepareQuery(SqlQuery query)**
1. protected override void **SelectFields(SqlQuery query)**
1. protected override bool **CanSelectField(Field field)** // This method is called for each field
1. protected override bool **ShouldSelectField(Field field)** // This method is called for each field
1. protected override void **SelectField(SqlQuery query, Field field)** // This method is called for each field
1. protected override void **OnBeforeExecuteQuery()**
1. protected override void **OnAfterExecuteQuery()**
1. protected override void **OnReturn()** // Last called


# LIST HANDLER 
**MyListHandler : ListRequestHandler<MyRow>**

Properties:

```cs
    protected static IEnumerable<IListBehavior> cachedBehaviors;
    protected IEnumerable<IListBehavior> behaviors;
    protected TListRequest Request;
    protected TListResponse Response;
    protected TRow Row;

    public ListRequestHandler();

    public IDbConnection Connection { get; }
    public SqlQuery Query { get; }
    public IDictionary<string, object> StateBag { get; }

    public TListResponse Process(IDbConnection connection, TListRequest request);
```

Calling sequence of the overiddable methods:

1. protected override IEnumerable<IListBehavior> **GetBehaviors()**
1. protected override void **ValidateRequest()**
1. protected override void **ValidatePermissions()**
1. protected override SqlQuery **CreateQuery()**
1. protected override void **PrepareQuery(SqlQuery query)**
1. protected override void **SelectFields(SqlQuery query)**
1. protected override bool **AllowSelectField(Field field)** // This method is called for each field
1. protected override bool **ShouldSelectField(Field field)** // This method is called for each field
1. protected override void **SelectField(SqlQuery query, Field field)** // This method is called for each field
1. protected override void **ApplyKeyOrder(SqlQuery query)**
1. protected override void **ApplyContainsText(SqlQuery query, string containsText)**
1. protected override void **ApplySort(SqlQuery query)**
1. protected override void **ApplySortBy(SqlQuery query, SortBy sortBy)**
1. protected override void **ApplyFilters(SqlQuery query)**
1. protected override void **ApplyEqualityFilter(SqlQuery query)**
1. protected override void **ApplyCriteria(SqlQuery query)**
1. protected override void **ApplyIncludeDeletedFilter(SqlQuery query)**
1. protected override void **OnBeforeExecuteQuery()**
1. protected override MyRow **ProcessEntity(MyRow row)** // Once per record
1. protected override void **OnAfterExecuteQuery()**
1. protected override void **OnReturn()** // Last called

 
