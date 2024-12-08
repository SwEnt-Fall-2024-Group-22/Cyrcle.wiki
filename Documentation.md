# Offline

![image](https://github.com/user-attachments/assets/8c8bdd0e-56ea-4079-9236-a934ddec68a7)



# Users
## Sign-in
<img width="824" alt="image" src="https://github.com/user-attachments/assets/13407d50-c833-468c-a4f9-78760ebb55d5">

## Updating profile
<img width="1031" alt="image" src="https://github.com/user-attachments/assets/e2b378c3-f8ec-42cd-a452-0d5344766df5">



# Parkings

## How the parkings are fetched on the map screen.
- The map is segmented into tiles. 
- For each tile, every parkings on it is fetched at the same time.
- For each tile, the data is requested from the database only once then it is cached.
- We load each tile in the view of the user + some more for fluidity.
- The tiles are currently 0.1x0.1, they are modular and can be adapted


## How the parkings are fetched on the list screen.
_The processing happening in the viewmodel to get the correct data to the UI is decomposed in multiple parts, here is a summary_ :


When arriving on the list screen : 
![image](https://github.com/user-attachments/assets/060d7eef-7106-4b19-a0c6-10a31c31b20f)

When the user scrolls to the bottom of the list :
![image](https://github.com/user-attachments/assets/a64c40b9-9afd-4405-99e7-02df085e9bb1)


 