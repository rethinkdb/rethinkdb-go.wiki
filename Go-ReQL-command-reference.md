# Accessing ReQL
All ReQL queries begin from the top-level module.

- [Connect](https://godoc.org/github.com/dancannon/gorethink#Connect) - Connect creates a new database session. To view the available connection options see ConnectOpts.
- [Close](https://godoc.org/github.com/dancannon/gorethink#Close) - Close closes the session
- [Reconnect](https://godoc.org/github.com/dancannon/gorethink#Reconnect) - Reconnect closes and re-opens a session.
- [Run](https://godoc.org/github.com/dancannon/gorethink#Term.Run) - Run runs a query using the given connection.
- [RunWrite](https://godoc.org/github.com/dancannon/gorethink#Term.RunWrite) - RunWrite runs a query using the given connection but unlike Run automatically scans the result into a variable of type WriteResponss. This function should be used if you are running a write query (such as Insert, Update, TableCreate, etc...)
- [Exec](https://godoc.org/github.com/dancannon/gorethink#Term.Exec) - Exec runs the query but does not return the result.
- [NoReplyWait](https://godoc.org/github.com/dancannon/gorethink#NoReplyWait) - NoReplyWait ensures that previous queries with the noreply flag have been processed by the server. Note that this guarantee only applies to queries run on the given connection.

# Cursors
- [Next](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - Next retrieves the next document from the result set, blocking if necessary.
- [All](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - All retrieves all documents from the result set into the provided slice and closes the cursor.
- [One](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - One retrieves a single document from the result set into the provided slice and closes the cursor.
- [Listen](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - Listen listens for rows from the database and sends the result onto the given channel
- [IsNil](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - IsNil tests if the current row is nil.
- [Err](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - Err returns nil if no errors happened during iteration, or the actual error otherwise.
- [Close](https://godoc.org/github.com/dancannon/gorethink#Cursor.Exec) - Close closes the cursor, preventing further enumeration.

# Manipulating databases
- [DBCreate](https://godoc.org/github.com/dancannon/gorethink#DBCreate)
- [DBDrop](https://godoc.org/github.com/dancannon/gorethink#DBDrop)
- [DBList](https://godoc.org/github.com/dancannon/gorethink#DBList)

# Manipulating tables
- [TableCreate](https://godoc.org/github.com/dancannon/gorethink#Term.TableCreate)
- [TableDrop](https://godoc.org/github.com/dancannon/gorethink#Term.TableDrop)
- [TableList](https://godoc.org/github.com/dancannon/gorethink#Term.TableList)
- [IndexCreate](https://godoc.org/github.com/dancannon/gorethink#Term.IndexCreate)
- [IndexDrop](https://godoc.org/github.com/dancannon/gorethink#Term.IndexDrop)
- [IndexList](https://godoc.org/github.com/dancannon/gorethink#Term.IndexList)
- [IndexRename](https://godoc.org/github.com/dancannon/gorethink#Term.IndexRename)
- [IndexStatus](https://godoc.org/github.com/dancannon/gorethink#Term.IndexStatus)
- [IndexWait](https://godoc.org/github.com/dancannon/gorethink#Term.IndexWait)
- [Changes](https://godoc.org/github.com/dancannon/gorethink#Term.Changes)

# Writing data
- [Insert](https://godoc.org/github.com/dancannon/gorethink#Term.Insert)
- [Update](https://godoc.org/github.com/dancannon/gorethink#Term.Update)
- [Replace](https://godoc.org/github.com/dancannon/gorethink#Term.Replace)
- [Delete](https://godoc.org/github.com/dancannon/gorethink#Term.Delete)
- [Sync](https://godoc.org/github.com/dancannon/gorethink#Term.Sync)

# Selecting data
- [DB](https://godoc.org/github.com/dancannon/gorethink#DB)
- [Table](https://godoc.org/github.com/dancannon/gorethink#Term.Table)
- [Get](https://godoc.org/github.com/dancannon/gorethink#Term.Get)
- [GetAll](https://godoc.org/github.com/dancannon/gorethink#Term.GetAll)
- [Between](https://godoc.org/github.com/dancannon/gorethink#Term.Between)
- [Filter](https://godoc.org/github.com/dancannon/gorethink#Term.Filter)
- [Between](https://godoc.org/github.com/dancannon/gorethink#Term.Between)

# Joins
- [InnerJoin](https://godoc.org/github.com/dancannon/gorethink#Term.InnerJoin)
- [OuterJoin](https://godoc.org/github.com/dancannon/gorethink#Term.OuterJoin)
- [EqJoin](https://godoc.org/github.com/dancannon/gorethink#Term.EqJoin)
- [Zip](https://godoc.org/github.com/dancannon/gorethink#Term.Zip)

# Transformations
- [Map](https://godoc.org/github.com/dancannon/gorethink#Term.Map)
- [WithFields](https://godoc.org/github.com/dancannon/gorethink#Term.WithFields)
- [ConcatMap](https://godoc.org/github.com/dancannon/gorethink#Term.ConcatMap)
- [OrderBy](https://godoc.org/github.com/dancannon/gorethink#Term.OrderBy)
- [Skip](https://godoc.org/github.com/dancannon/gorethink#Term.Skip)
- [Limit](https://godoc.org/github.com/dancannon/gorethink#Term.Limit)
- [Slice](https://godoc.org/github.com/dancannon/gorethink#Term.Slice)
- [Nth](https://godoc.org/github.com/dancannon/gorethink#Term.Nth)
- [OffsetsOf](https://godoc.org/github.com/dancannon/gorethink#Term.OffsetsOf)
- [IsEmpty](https://godoc.org/github.com/dancannon/gorethink#Term.IsEmpty)
- [Union](https://godoc.org/github.com/dancannon/gorethink#Term.Union)
- [Sample](https://godoc.org/github.com/dancannon/gorethink#Term.Sample)

# Aggregation
- [Group](https://godoc.org/github.com/dancannon/gorethink#Term.Group)
- [MutliGroup](https://godoc.org/github.com/dancannon/gorethink#Term.MutliGroup)
- [GroupByIndex](https://godoc.org/github.com/dancannon/gorethink#Term.GroupByIndex)
- [MutliGroupByIndex](https://godoc.org/github.com/dancannon/gorethink#Term.MutliGroupByIndex)
- [Ungroup](https://godoc.org/github.com/dancannon/gorethink#Term.Ungroup)
- [Reduce](https://godoc.org/github.com/dancannon/gorethink#Term.Reduce)
- [Count](https://godoc.org/github.com/dancannon/gorethink#Term.Count)
- [Sum](https://godoc.org/github.com/dancannon/gorethink#Term.Sum)
- [Avg](https://godoc.org/github.com/dancannon/gorethink#Term.Avg)
- [Min](https://godoc.org/github.com/dancannon/gorethink#Term.Min)
- [Max](https://godoc.org/github.com/dancannon/gorethink#Term.Max)
- [Distinct](https://godoc.org/github.com/dancannon/gorethink#Term.Distinct)
- [Contains](https://godoc.org/github.com/dancannon/gorethink#Term.Contains)

# Document manipulation
- [Row](https://godoc.org/github.com/dancannon/gorethink#Row) - Returns the currently visited document.
- [Field](https://godoc.org/github.com/dancannon/gorethink#Term.Field) - Get a single field from an object. (equivalent to `()` in the JS driver)
- [Pluck](https://godoc.org/github.com/dancannon/gorethink#Term.Pluck)
- [Without](https://godoc.org/github.com/dancannon/gorethink#Term.Without)
- [Merge](https://godoc.org/github.com/dancannon/gorethink#Term.Merge)
- [Append](https://godoc.org/github.com/dancannon/gorethink#Term.Append)
- [Prepend](https://godoc.org/github.com/dancannon/gorethink#Term.Prepend)
- [Difference](https://godoc.org/github.com/dancannon/gorethink#Term.Difference)
- [SetInsert](https://godoc.org/github.com/dancannon/gorethink#Term.SetInsert)
- [SetUnion](https://godoc.org/github.com/dancannon/gorethink#Term.SetUnion)
- [SetDifference](https://godoc.org/github.com/dancannon/gorethink#Term.SetDifference)
- [HasFields](https://godoc.org/github.com/dancannon/gorethink#Term.HasFields)
- [InsertAt](https://godoc.org/github.com/dancannon/gorethink#Term.InsertAt)
- [SpliceAt](https://godoc.org/github.com/dancannon/gorethink#Term.SpliceAt)
- [DeleteAt](https://godoc.org/github.com/dancannon/gorethink#Term.DeleteAt)
- [ChangeAt](https://godoc.org/github.com/dancannon/gorethink#Term.ChangeAt)
- [Keys](https://godoc.org/github.com/dancannon/gorethink#Term.Keys)
- [Literal](https://godoc.org/github.com/dancannon/gorethink#Term.Literal)
- [Object](https://godoc.org/github.com/dancannon/gorethink#Term.Object)

# String manipulation
- [Match](https://godoc.org/github.com/dancannon/gorethink#Term.Match)
- [Split](https://godoc.org/github.com/dancannon/gorethink#Term.Split)
- [Upcase](https://godoc.org/github.com/dancannon/gorethink#Term.Upcase)
- [Downcase](https://godoc.org/github.com/dancannon/gorethink#Term.Downcase)

# Math and logic
- [Add](https://godoc.org/github.com/dancannon/gorethink#Term.Add)
- [Sub](https://godoc.org/github.com/dancannon/gorethink#Term.Sub)
- [Mul](https://godoc.org/github.com/dancannon/gorethink#Term.Mul)
- [Div](https://godoc.org/github.com/dancannon/gorethink#Term.Div)
- [Mod](https://godoc.org/github.com/dancannon/gorethink#Term.Mod)
- [And](https://godoc.org/github.com/dancannon/gorethink#Term.And)
- [Or](https://godoc.org/github.com/dancannon/gorethink#Term.Or)
- [Eq](https://godoc.org/github.com/dancannon/gorethink#Term.Eq)
- [Ne](https://godoc.org/github.com/dancannon/gorethink#Term.Ne)
- [Gt](https://godoc.org/github.com/dancannon/gorethink#Term.Gt)
- [Ge](https://godoc.org/github.com/dancannon/gorethink#Term.Ge)
- [Lt](https://godoc.org/github.com/dancannon/gorethink#Term.Lt)
- [Le](https://godoc.org/github.com/dancannon/gorethink#Term.Le)
- [Not](https://godoc.org/github.com/dancannon/gorethink#Not)
- [Random](https://godoc.org/github.com/dancannon/gorethink#Random)

# Dates and times
- [Now](https://godoc.org/github.com/dancannon/gorethink#Now)
- [Time](https://godoc.org/github.com/dancannon/gorethink#Time)
- [EpochTime](https://godoc.org/github.com/dancannon/gorethink#EpochTime)
- [ISO8601](https://godoc.org/github.com/dancannon/gorethink#ISO8601)
- [InTimezone](https://godoc.org/github.com/dancannon/gorethink#Term.InTimezone)
- [Timezone](https://godoc.org/github.com/dancannon/gorethink#Term.Timezone)
- [During](https://godoc.org/github.com/dancannon/gorethink#Term.During)
- [Date](https://godoc.org/github.com/dancannon/gorethink#Term.Date)
- [TimeOfDay](https://godoc.org/github.com/dancannon/gorethink#Term.TimeOfDay)
- [Year](https://godoc.org/github.com/dancannon/gorethink#Term.Year)
- [Month](https://godoc.org/github.com/dancannon/gorethink#Term.Month)
- [Day](https://godoc.org/github.com/dancannon/gorethink#Term.Day)
- [DayOfWeek](https://godoc.org/github.com/dancannon/gorethink#Term.DayOfWeek)
- [DayOfYear](https://godoc.org/github.com/dancannon/gorethink#Term.DayOfYear)
- [Hours](https://godoc.org/github.com/dancannon/gorethink#Term.Hours)
- [Minutes](https://godoc.org/github.com/dancannon/gorethink#Term.Minutes)
- [Seconds](https://godoc.org/github.com/dancannon/gorethink#Term.Seconds)
- [ToISO8601](https://godoc.org/github.com/dancannon/gorethink#Term.ToISO8601)
- [ToEpochTime](https://godoc.org/github.com/dancannon/gorethink#Term.ToEpochTime)

# Control structures
- [Args](https://godoc.org/github.com/dancannon/gorethink#Args) - `Args` is a special term that’s used to splice an array of arguments into another term.
- [Binary](https://godoc.org/github.com/dancannon/gorethink#Binary) - Encapsulate binary data within a query.
- [Do](https://godoc.org/github.com/dancannon/gorethink#Do) - Call an anonymous function using return values from other ReQL commands or queries as arguments.
- [Branch](https://godoc.org/github.com/dancannon/gorethink#Branch) - Evaluate one of two control paths based on the value of an expression.
- [ForEach](https://godoc.org/github.com/dancannon/gorethink#Term.ForEach) - Loop over a sequence, evaluating the given write query for each element.
- [Range](https://godoc.org/github.com/dancannon/gorethink#Range) - Generate a stream of sequential integers in a specified range.
- [Error](https://godoc.org/github.com/dancannon/gorethink#Error) - Throw a runtime error.
- [Default](https://godoc.org/github.com/dancannon/gorethink#Term.Default) - Handle non-existence errors.
- [Expr](https://godoc.org/github.com/dancannon/gorethink#Expr) - Construct a ReQL JSON value from a native type.
- [JS](https://godoc.org/github.com/dancannon/gorethink#JS) - Create a javascript expression.
- [CoerceTo](https://godoc.org/github.com/dancannon/gorethink#Term.CoerceTo) - Convert a value of one type into another.
- [TypeOf](https://godoc.org/github.com/dancannon/gorethink#Term.TypeOf) - Gets the type of a value.
- [Info](https://godoc.org/github.com/dancannon/gorethink#Term.Info) - Get information about a ReQL value.
- [JSON](https://godoc.org/github.com/dancannon/gorethink#JSON) - Parse a JSON string on the server.
- [ToJSON](https://godoc.org/github.com/dancannon/gorethink#Term.ToJSON) - Convert a ReQL value or object to a JSON string.
- [HTTP](https://godoc.org/github.com/dancannon/gorethink#HTTP) - Retrieve data from the specified URL over HTTP.
- [UUID](https://godoc.org/github.com/dancannon/gorethink#UUID) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.

# Geospatial commands
- [Circle](https://godoc.org/github.com/dancannon/gorethink#Circle) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Distance](https://godoc.org/github.com/dancannon/gorethink#Term.Distance) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Fill](https://godoc.org/github.com/dancannon/gorethink#Term.Fill) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [GeoJSON](https://godoc.org/github.com/dancannon/gorethink#GeoJSON) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [ToGeoJSON](https://godoc.org/github.com/dancannon/gorethink#Term.ToGeoJSON) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [GetIntersecting](https://godoc.org/github.com/dancannon/gorethink#Term.GetIntersecting) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [GetNearest](https://godoc.org/github.com/dancannon/gorethink#Term.GetNearest) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Includes](https://godoc.org/github.com/dancannon/gorethink#Term.Includes) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Intersects](https://godoc.org/github.com/dancannon/gorethink#Term.Intersects) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Line](https://godoc.org/github.com/dancannon/gorethink#Line) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Point](https://godoc.org/github.com/dancannon/gorethink#Point) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [Polygon](https://godoc.org/github.com/dancannon/gorethink#Polygon) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [PolygonSub](https://godoc.org/github.com/dancannon/gorethink#Term.PolygonSub) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.
- [UUID](https://godoc.org/github.com/dancannon/gorethink#UUID) - Return a UUID (universally unique identifier), a string that can be used as a unique ID.