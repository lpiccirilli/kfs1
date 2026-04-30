
sudo losetup -fP disk.img

sudo losetup -j disk.img

sudo mount /dev/loop22p1 mnt

sudo cp myos.elf mnt/boot/

sudo umount mnt

sudo losetup -d /dev/loop22

make run
