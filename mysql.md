# mysql
Database management system for SQL select and update

## app/main.hs

### main :: IO ()
```haskell
main :: IO ()
main = do
  str <- getLine
  mainIO $ str
```

### mainIO :: String -> IO ()
```haskell
-- |
-- >>> mainIO "Test; SelectS; (name)"
-- [["aaa"],["bbb"],["ccc"]]
-- >>> mainIO "Test; SelectKS; (1,name)"
-- [["aaa"]]
-- >>> mainIO "User; SelectKSS; (1,id,name)"
-- [["1","aaa"]]
-- >>> mainIO "Friend; SelectWS; (id_friend=8,name)"
-- [["friend_b"],["friend_c"]]
-- >>> mainIO "Friend; SelectWSS; (id_friend=8,id,name)"
-- [["9","friend_b"],["10","friend_c"]]
-- >>> mainIO "Student; SelectWSS; (id_teacher=11,name,class)"
-- [["student_a","3-A"],["student_b","3-B"],["student_c","3-C"]]
-- >>> mainIO "Student; SelectWWS; (id_teacher=11,class=3-B,name)"
-- [["student_b"]]
-- >>> mainIO "Student; SelectWWSS; (id_teacher=11,class=3-B,id,name)"
-- [["13","student_b"]]
--
-- >>> mainIO "FriendObj; SelectKS; (8,name)"
-- [["friend_b"],["friend_c"]]
-- >>> mainIO "FriendObj; SelectKSS; (8,id_friend,name)"
-- [["9","friend_b"],["10","friend_c"]]
-- >>> mainIO "StudentObj; SelectKSS; (11,name,class)"
-- [["student_a","3-A"],["student_b","3-B"],["student_c","3-C"]]
-- >>> mainIO "StudentObj; SelectKWS; (11,class=3-B,name)"
-- [["student_b"]]
-- >>> mainIO "StudentObj; SelectKWSS; (11,class=3-B,id_student,name)"
-- [["13","student_b"]]
--
-- >>> mainIO "NoSubQuery; SelectKRS; (8,friends,name)"
-- [["friend_b"],["friend_c"]]
-- >>> mainIO "NoSubQuery; SelectKRSS; (8,friends,id_friend,name)"
-- [["9","friend_b"],["10","friend_c"]]
-- >>> mainIO "NoSubQuery; SelectKRSS; (11,students,name,class)"
-- [["student_a","3-A"],["student_b","3-B"],["student_c","3-C"]]
-- >>> mainIO "NoSubQuery; SelectKRWS; (11,students,class=3-B,name)"
-- [["student_b"]]
-- >>> mainIO "NoSubQuery; SelectKRWSS; (11,students,class=3-B,id_student,name)"
-- [["13","student_b"]]
--
-- >>> mainIO "Test; SelectKSS; (1,name,code_test)"
-- [["aaa","A"]]
-- >>> mainIO "Test; UpdateKU; (1,name_test=AAA)"
-- [["1","aaa"]]
-- done: update
-- >>> mainIO "Test; UpdateKU; (1,code_test=Z)"
-- [["1","A"]]
-- done: update
-- >>> mainIO "Test; SelectKSS; (1,name,code_test)"
-- [["AAA","Z"]]
-- >>> mainIO "Test; UpdateKUU; (1,name_test=aaa,code_test=A)"
-- [["1","AAA","Z"]]
-- done: update
-- >>> mainIO "Test; SelectKSS; (1,name,code_test)"
-- [["aaa","A"]]
--
```


