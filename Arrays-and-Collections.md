### Arrays

Vault directly supports integer (int[]) and string (string[]) arrays. Other collection types are handled in a special way (see below).

###Collections and Lists

Vault expects IEnumerable<T> and IList<T> in models to have T be a type of view model, and will use Umbraco node IDs to populate these. 