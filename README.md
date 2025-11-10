
# Skill Assessment 1

## AIM:
Write an assembly language program in 8086 to reverse the elements of an array and store the reversed array in another memory location.


## APPARATUS REQUIRED:
- Personal Computer  
- DOSbox Software  

## ALGORITHM

### 1.Initialize pointers:
    Load the DS segment register with the data segment address.
    Set SI to point to the start of the original array arr.
    Set DI to point to the start of the target array rev.
    Set CX to the number of elements in the array (5 in this case).

### 2.Adjust the SI pointer:
    Add CX to SI to move SI just past the last element of arr.
    Decrement SI by 1 to point it to the last valid element.

### 3.Reverse loop:
    Repeat until CX becomes zero:
    Copy the byte pointed by SI (current element from the end of arr) to AL.
    Store AL at the position pointed by DI (current position in rev).
    Decrement SI to move backward through arr.
    Increment DI to move forward through rev.
    Decrement CX (handled implicitly by the LOOP instruction).

### 4.Terminate program with interrupt 21h service to exit.


## PROGRAM:

### Reversing an array:

```
DATA SEGMENT
    org 50h                  
    arr db 10h, 20h, 30h, 40h, 50h    

    org 60h                  
    rev db 5 dup(?)          
DATA ENDS

CODE SEGMENT
ASSUME CS:CODE, DS:DATA

START:
    mov ax, DATA
    mov ds, ax                

    lea si, arr               
    lea di, rev               
    mov cx, 5                 

    add si, cx
    dec si                   

REVERSE_LOOP:
    mov al, [si]
    mov [di], al
    dec si
    inc di
    loop REVERSE_LOOP

    mov ah, 4Ch
    int 21h
CODE ENDS
END START


```

## Program in DOSbox: 

<img width="643" height="405" alt="image" src="https://github.com/user-attachments/assets/53988da9-3a19-45aa-8589-cbb0d4b9435d" />
<img width="637" height="214" alt="image" src="https://github.com/user-attachments/assets/111c31a1-e297-4cf1-8e17-8ab4e4d19421" />


## OUTPUT:

<img width="1249" height="748" alt="image" src="https://github.com/user-attachments/assets/a28ab1bc-6ea4-488c-a797-4af36c2f1107" />



## RESULT:
Thus ,The program to reverse the elements of an array and store the reversed array in another memory locationwas was done and shown the output.
