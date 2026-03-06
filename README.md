# Data-structure-partical-program-6
class Node:
    def __init__(self,data):
        self.data=data
        self.left=None
        self.right=None

def insert(root,data):
    if root==None:
        return Node(data)
    if data<root.data:
        root.left=insert(root.left,data)
    else:
        root.right=insert(root.right,data)
    return root

def search(root,key):
    if root==None:
        print "Book not found"
        return
    if root.data==key:
        print "Book found:",key
    elif key<root.data:
        search(root.left,key)
    else:
        search(root.right,key)

def inorder(root):
    if root:
        inorder(root.left)
        print root.data,
        inorder(root.right)

def delete(root,key):
    if root==None:
        return root
    if key<root.data:
        root.left=delete(root.left,key)
    elif key>root.data:
        root.right=delete(root.right,key)
    else:
        if root.left==None:
            return root.right
        elif root.right==None:
            return root.left
        temp=root.right
        while temp.left:
            temp=temp.left
        root.data=temp.data
        root.right=delete(root.right,temp.data)
    return root

root=None

while True:
    print "\n1.Insert 2.Search 3.Delete 4.Display 5.Exit"
    ch=input("Enter choice: ")

    if ch==1:
        x=input("Enter Book ID: ")
        root=insert(root,x)

    elif ch==2:
        x=input("Search Book ID: ")
        search(root,x)

    elif ch==3:
        x=input("Delete Book ID: ")
        root=delete(root,x)

    elif ch==4:
        print "Books in sorted order:"
        inorder(root)

    else:
        break
