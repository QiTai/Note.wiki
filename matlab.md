###  Sorting Structure Arrays based on Fields
+ easiest way

```matlab
PerfIndexStruct = struct('idx', num2cell(Index), 'perf', num2cell(FreqData{1, i}));    
[~, newIndex] = sort([PerfIndexStruct(:).perf]);
SortedPerfIndexStruct{i} = PerfIndexStruct(newIndex);
```

+ use `sortrows` to sort matrices (numeric or cells) based on specific columns.

```matlab
A = struct(
    'name', {'mike', 'doug', 'steve', 'loren', 'jiro', 'brett', 'seth'}, 
    'year', {2005, 2001, 1993, 1987, 2006, 2005, 1998}, ...
    'day', {'Mon', 'Fri', 'Wed', 'Fri', 'Mon', 'Mon', 'Mon'})
Acell = struct2cell(A);
sz = size(Acell);
% Convert to a matrix
Acell = reshape(Acell, sz(1), []); 
% Make each field a column
Acell = Acell';  
% Sort by first field "name"
Acell = sortrows(Acell, 1)
```

