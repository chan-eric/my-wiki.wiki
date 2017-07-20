there are a number of vendors who supply a number of items. two or more vendors can supply same item. As input, an array of venders and items in the form of &amp;lt;vendorID, itemID&amp;gt;. you need to write a function called findVendersWithMaxDuplicates() to output an array of vendorID with maximum duplicate item. Function should be logical and optimized for time.  

& < vendorID, itemID & >



findVendersWithMaxDuplicates(String[] )




2. Convert hex string to int and vice versa.  

A12E -> ??
12387293 - > ?? in hex


3. Check if all the leaves are at the same level in a binary tree  
def leaf_level(root,level,firstlevel):
    if root is None:
        return True

    if root.left is None and root.right is None: #leaf encountered
        if(firstlevel == 0): #first leaf
            firstlevel = level
            return True
        elif level == firstlevel: #check if leaf is at same level as first leaf
            return True
        else:
            return False

    #recursively call on its children
    return leaf_level(root.left,level+1,firstlevel) and leaf_level(root.right,level+1,firstlevel)

leaf_level(Tree.root,0,0)

4. Write program to find the same values in two integer arrays.  

5. Given an array of integers and k, print all the pairs of numbers (a,b), both of them inside the array, such that a+b=k  
