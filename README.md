# NAS-Attatchment

## Objective

Adding a Network attached storage to expand storage capabilities of my media server

### Lessons learned

- A more in-depth view into the linux system

### Tools Used

- CENMATE hybrid 4 bay nas/das
- 1 4tb 3.5 hdd (reused from recycled gaming pc setup)
- 2 500gb 2.5 hdd (reused from old laptops)
- 1 250gb sata m.2

## Set up 

- Install hdd/m.2 into NAS
- The CENMATE makes this as plug and play as possible with 3.5 inch locking into place with the plastic clips on the sides and 2.5 hdd being screwed in with provided hardware
- m.2 drives slide in to the mounting port and the rubber grommet holds them in place
- NOTE this specific CENMATE enclosure is not compatible with the SATA m.2 so the recovered drive I found in a broken laptop will be saved for another project
- Plug in powersupply and data cable with your choice of USB A to USB C or USB C to USB C
- Use lsblk -f to view drives

<img width="1182" height="788" alt="Screenshot (7)" src="https://github.com/user-attachments/assets/8f59bf13-96eb-49c0-a8b1-8dfdb53a4e47" />


- Use sudo mount /dev/sdb1 /mnt/external
- Note sdb1 may not be the drive you wish to mount and /mnt/external may not be the path you wish to mount to

## Reformat Drives 

- Note I used diskpart on my windows pc to clear disks prior to setting up my server so this will not work in linux though there are comparable tools to do the job
- Type diskpart to enter tool

<img width="1188" height="807" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/003beaa4-f945-4588-9de9-d879de83b43c" />


- Type list disk to view disk
- Type select disk X for your selected volume
- Type Clean to remove old data
- Type create primary partition to create a partion
- Type format fs=exfat (fs=exfat may change if your desired file system differs) 

## Create a persistent mount of the drive

- Use sudo blkid to find relevant UUID and notate subsequent id

<img width="1190" height="798" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/b9f9bc89-ff0c-4895-b35c-71e6a2086bcb" />

- Use sudo nano /etc/fstab to open nano text editor
- Use a hash to denotate any notes desired
- enter UUID=xxxx-xxxx /mnt/external exfat defaults,uid=1000,gid=1000,umask=022,nofail 0 0 in the file to create persistence (UUID will be unique) for the drive

<img width="1196" height="782" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/0e81a943-d09a-4b1e-b819-1564c6091c36" />


- NOTE Failure to provide the proper entry may provide persistence but with an exfat format as I have chosen to use in this application will not allow for permissions to be changed. These file formats will have permissions set as they are when mounted. mounting to a root directory such as /mnt/example will cause an inability to add or alter files on the drive.
