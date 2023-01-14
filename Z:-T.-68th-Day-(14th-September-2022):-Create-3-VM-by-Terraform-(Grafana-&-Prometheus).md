##
**Assign:** <br>
เตรียมเครื่องสำหรับทดสอบ 3 vm # cpu 2 ram 4 <br>
proxmox: https://192.168.60.111:8006 <br>
    cpu: 2 vcore <br>
    ram: 4 GB    <br>
    disk: 40 GB  <br>

- vm1 
    ทำการติดตั้ง service nginx เป็น web server สำหรับ run php application <br>
    web service wordpress  <br>
        nginx vhost web1 + php <br>

- vm2
    ทำการติดตั้ง service nginx เป็น web server สำหรับ run php application บน docker container 
    docker container wordpress # install as container  <br>
        nginx vhost web2 + php <br>

- vm3 
    ทำการติดตั้ง database service mysql version 8 <br>
    ทำการสร้าง user root สำหรับดูแลระบบ <br>
    ทำการสร้าง database และ user สำหรับ app web1 และ web2 <br>
    mysql database <br>
        dbweb1 # สร้าง user แยกด้วยนะ <br>
        dbweb2 # สร้าง user แยกด้วยนะ <br>

- สุดท้ายเมื่อ setup สำเร็จแล้วเราจะเอาพวกนี้ไปทำ Observeability ด้วย Gafrana กัน

## VM
- 192.168.60.122 => nginx + php + wordpress
- 192.168.60.123 => Container nginx + wordpress-php8.1-fpm
- 192.168.60.124 => Mysql

## Terraform
- ต้องมีการ install terraform ก่อนจึงจะสามารถใช้งานได้
- ต้องมี template (ubuntu-2004-cloudinit-template) ก่อนถึงจะสร้างเครื่องพร้อมกันได้
- เวลาจะสร้างเครื่องใหม่ให้ลบไฟล์ .terraform.lock.hcl และ terraform.tfstate ก่อนทุกครั้ง ถึงจะใช้ไฟล์เดิมเพื่อสร้างเครื่องใหม่ได้
**Steps:** <br>
1. Create Folder: grafana-prometheus (Machine: FennecFoxy-macbook)
```
$ cd /Users/blackpearl/Desktop/workspaces
$ mkdir grafana-prometheus
```
2. Open Vscode
```
$ code .
```
3. Create file: main.tf
```
resource "proxmox_vm_qemu" "test-terraform-01" {
  name              = "wordpress"
  desc              = ""
  target_node       = "PVE-HOST111"
  vmid              = "10060122"
  clone             = "ubuntu-2004-cloudinit-template"
  full_clone        = true 

  timeouts {
    create = "1s"
    delete = "1s"
  }

  os_type           = "ubuntu"
  cores             = 2
  sockets           = 1
  vcpus             = 0
  cpu               = "host"
  memory            = 4096
  scsihw            = "virtio-scsi-pci"
  bootdisk          = "virtio0"

  disk {
    type = "virtio"
    storage = "local-lvm"
    iothread = 1
    discard = "on"
    size  = "50G"
  }

  network {
    model           = "virtio"
    bridge          = "vmbr2"
  }

  lifecycle {
    ignore_changes  = [
      network,
    ]
  }

  # Cloud Init Settings
  ipconfig0         = "ip=192.168.60.122/24,gw=192.168.60.254"
  ciuser            = var.ci_user
  cipassword        = var.ci_password

  sshkeys = <<EOF
  ${var.ssh_key}
  EOF
}

resource "proxmox_vm_qemu" "test-terraform-02" {
  name              = "wordpress-container"
  desc              = ""
  target_node       = "PVE-HOST111"
  vmid              = "10060123"
  clone             = "ubuntu-2004-cloudinit-template"
  full_clone        = true 

  timeouts {
    create = "1s"
    delete = "1s"
  }

  os_type           = "ubuntu"
  cores             = 2
  sockets           = 1
  vcpus             = 0
  cpu               = "host"
  memory            = 4096
  scsihw            = "virtio-scsi-pci"
  bootdisk          = "virtio0"

  disk {
    type = "virtio"
    storage = "local-lvm"
    iothread = 1
    discard = "on"
    size  = "50G"
  }

  network {
    model           = "virtio"
    bridge          = "vmbr2"
  }

  lifecycle {
    ignore_changes  = [
      network,
    ]
  }

  # Cloud Init Settings
  ipconfig0         = "ip=192.168.60.123/24,gw=192.168.60.254"
  ciuser            = var.ci_user
  cipassword        = var.ci_password

  sshkeys = <<EOF
  ${var.ssh_key}
  EOF
}

resource "proxmox_vm_qemu" "test-terraform-03" {
  name              = "mysql"
  desc              = ""
  target_node       = "PVE-HOST111"
  vmid              = "10060124"
  clone             = "ubuntu-2004-cloudinit-template"
  full_clone        = true 

  timeouts {
    create = "1s"
    delete = "1s"
  }

  os_type           = "ubuntu"
  cores             = 2
  sockets           = 1
  vcpus             = 0
  cpu               = "host"
  memory            = 4096
  scsihw            = "virtio-scsi-pci"
  bootdisk          = "virtio0"

  disk {
    type = "virtio"
    storage = "local-lvm"
    iothread = 1
    discard = "on"
    size  = "50G"
  }

  network {
    model           = "virtio"
    bridge          = "vmbr2"
  }

  lifecycle {
    ignore_changes  = [
      network,
    ]
  }

  # Cloud Init Settings
  ipconfig0         = "ip=192.168.60.124/24,gw=192.168.60.254"
  ciuser            = var.ci_user
  cipassword        = var.ci_password

  sshkeys = <<EOF
  ${var.ssh_key}
  EOF
}

```
4. Create file: provider.tf
```
terraform {
  required_version = ">= 0.14"
  required_providers {
    proxmox = {
      source = "telmate/proxmox"
    }
  }

}

provider "proxmox" {
  pm_parallel       = 1
  pm_tls_insecure   = true
  pm_api_url        = var.pm_api_url
  pm_password       = var.pm_password
  pm_user           = var.pm_user
} 

```
5. Create file: variables.tf
```
variable "pm_api_url" {
  default = "https://192.168.60.111:8006/api2/json"
}

variable "pm_user" {
default = "root@pam"
}

variable "pm_password" {
default = "ClickNext@UAT"
} 

variable "ci_user" {
    default = "ubuntu"
}

variable "ci_password" {
    default = "ClickNext@123"
}

variable "ssh_key" {
  default = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCk5Zn072Q3C4cDjYabp5MiFqEh7eVbpa8tlPwUzZdl1AxdJ11s+x4OUsYxeFeDdMZqN3ntIla/0JFRgfIj0DOoz5LVc1/l8Ch30T5HaS4tyHFmfUNRwSjV4fthyC5uQcZUWOonWS8p71K3PvqnqXCbkKx8dPls7KQkV2NZC+e1EOZ2yZhrKA+Yrc49dWl+V+N4aXTwv7GyorzmdZgLcyGxhUJLcDLPTqXA/5pkoKILuoho1qdxR8KRKHrIK/GmaJ7dfiFdDqsUXJsAS19roHDBZHzRk07WEFDYcoG89OOMIKPpTdIBS4dK7d4fcll/O6eMIMITaqVfFSHrJbn93mQ/JcrckErOa5NjHjc3aZeWwqLpNQnywAVu+rHIk5Oz6et4cv1q3MjhaX9P3/DyRuiguTszQkKss19wC7krEqRY692571ewMKQq4bNIPUCkLzX5eYUvT9jqhFHdIOV9Mf93v2MYJsVKAFuLk2GhOQ9Gp7UVtM8K1QlhKI1PUazwoM0= FennecFoxy@MacBook-Pro.local"
}

```
6. Install proxmox provider
```
$ terraform init
```
7. Check detail before apply
```
$ terraform plan
```
8. Apply Terraform
```
$ terraform apply
```
9. Completed. (อยากดูการแก้ไขแบบละเอียดได้ใน Docs: 17th & 18th Day: Create VM (Terraform) & Forticlient VPN & Redis)

## Problem
- เขียน Syntax ผิดเลยทำให้สร้าง terraform ไม่สำเร็จในตอนแรก (วิธีแก้: เช็ค Syntax ให้ละเอียด)
- จาก 3 ตัวมีเขียน Syntax ถูกแค่ 1 ตัว ดังนั้นจาก 3 เครื่องเลยใช้ได้แค่เครื่อวเดียว (วิธีแก้: เช็ค Syntax ให้ละเอียด)
- ตอนแรกไม่สามารถ Install php7.4-fpm ได้เพราะว่า ubuntu 20.04 ไม่ support 

## Reference
- https://askubuntu.com/questions/1231381/unable-to-install-php-7-3-on-ubuntu-20-04 (Install php-fpm)
- https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Nginx-PHP-FPM-config-example (Setup config between nginx & php-fpm)
