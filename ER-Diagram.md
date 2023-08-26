# Entity-Relationship Diagram (aka ER/ERA diagram)

This page depicts the ER diagram for the solution's database. It seems the old database broke some normal forms in its quest to be unnecessary complicated. The main focus on creating the new database's ER diagram is to make it dumb simple.

## New diagram
### V4
![er_model_v4](https://github.com/foivz/pop-app-backend/assets/11699688/babdfe94-252f-46b6-9fc2-3b5fceae2d19)

New:
- instead of 'users' enttity storing user's current refresh token, now there is a new table entity designed specifically for the token's safe storage, with all information there as well

### V3
![er_model_v3](https://github.com/foivz/pop-app-backend/assets/11699688/24e4dd30-2bc8-4c6d-aa96-fb9f7e8e7543)

New:
- user contains currently active refresh token of 64 bytes

### V2
![er_model_v2](https://github.com/foivz/pop-app-backend/assets/11699688/258aa441-7143-4607-b4e7-99caa5769647)

New:
- products and packages connected to stores

### SQL Code (V2)
```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`events`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`events` (
  `id_event` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `date_created` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `is_active` TINYINT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_event`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`stores`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`stores` (
  `id_store` INT NOT NULL AUTO_INCREMENT,
  `events_id_event` INT NOT NULL,
  `store_name` VARCHAR(255) NOT NULL,
  `balance` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_store`),
  INDEX `fk_stores_events1_idx` (`events_id_event` ASC) VISIBLE,
  CONSTRAINT `fk_stores_events1`
    FOREIGN KEY (`events_id_event`)
    REFERENCES `mydb`.`events` (`id_event`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`roles`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`roles` (
  `id_role` INT NOT NULL AUTO_INCREMENT,
  `role_name` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id_role`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`users` (
  `id_user` INT NOT NULL AUTO_INCREMENT,
  `roles_id_role` INT NOT NULL,
  `events_id_event` INT NULL,
  `stores_id_store` INT NULL,
  `name` VARCHAR(45) NOT NULL,
  `surname` VARCHAR(45) NOT NULL,
  `email` VARCHAR(45) NOT NULL,
  `username` VARCHAR(45) NOT NULL,
  `password_salt` NCHAR(32) NOT NULL,
  `password_hash` NCHAR(64) NOT NULL,
  `date_registered` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `balance` INT NOT NULL DEFAULT 0,
  `is_accepted` TINYINT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_user`),
  INDEX `fk_users_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  INDEX `fk_users_events1_idx` (`events_id_event` ASC) VISIBLE,
  INDEX `fk_users_roles1_idx` (`roles_id_role` ASC) VISIBLE,
  CONSTRAINT `fk_users_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_users_events1`
    FOREIGN KEY (`events_id_event`)
    REFERENCES `mydb`.`events` (`id_event`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_users_roles1`
    FOREIGN KEY (`roles_id_role`)
    REFERENCES `mydb`.`roles` (`id_role`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices` (
  `id_invoice` INT NOT NULL AUTO_INCREMENT,
  `stores_id_store` INT NOT NULL,
  `users_id_user` INT NOT NULL,
  `code` VARCHAR(8) NOT NULL,
  `date_issued` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `discount` INT NULL,
  `total` INT NOT NULL,
  PRIMARY KEY (`id_invoice`),
  INDEX `fk_invoices_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  INDEX `fk_invoices_users1_idx` (`users_id_user` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_users1`
    FOREIGN KEY (`users_id_user`)
    REFERENCES `mydb`.`users` (`id_user`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`products` (
  `id_product` INT NOT NULL AUTO_INCREMENT,
  `stores_id_store` INT NOT NULL,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT NOT NULL,
  `image` VARCHAR(255) NULL,
  `price` INT NOT NULL,
  `quantity` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_product`, `stores_id_store`),
  INDEX `fk_products_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  CONSTRAINT `fk_products_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`packages`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`packages` (
  `id_package` INT NOT NULL AUTO_INCREMENT,
  `stores_id_store` INT NOT NULL,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT NOT NULL,
  `image` VARCHAR(255) NULL,
  `discount_on_items` INT NOT NULL,
  `amount` INT NULL,
  PRIMARY KEY (`id_package`, `stores_id_store`),
  INDEX `fk_packages_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  CONSTRAINT `fk_packages_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`packages_has_products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`packages_has_products` (
  `packages_id_package` INT NOT NULL,
  `products_id_product` INT NOT NULL,
  PRIMARY KEY (`packages_id_package`, `products_id_product`),
  INDEX `fk_packages_has_products_products1_idx` (`products_id_product` ASC) VISIBLE,
  INDEX `fk_packages_has_products_packages1_idx` (`packages_id_package` ASC) VISIBLE,
  CONSTRAINT `fk_packages_has_products_packages1`
    FOREIGN KEY (`packages_id_package`)
    REFERENCES `mydb`.`packages` (`id_package`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_packages_has_products_products1`
    FOREIGN KEY (`products_id_product`)
    REFERENCES `mydb`.`products` (`id_product`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices_has_packages`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices_has_packages` (
  `invoices_id_invoice` INT NOT NULL,
  `packages_id_package` INT NOT NULL,
  `amount` INT NOT NULL,
  PRIMARY KEY (`invoices_id_invoice`, `packages_id_package`),
  INDEX `fk_invoices_has_packages_packages1_idx` (`packages_id_package` ASC) VISIBLE,
  INDEX `fk_invoices_has_packages_invoices1_idx` (`invoices_id_invoice` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_has_packages_invoices1`
    FOREIGN KEY (`invoices_id_invoice`)
    REFERENCES `mydb`.`invoices` (`id_invoice`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_has_packages_packages1`
    FOREIGN KEY (`packages_id_package`)
    REFERENCES `mydb`.`packages` (`id_package`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices_has_products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices_has_products` (
  `invoices_id_invoice` INT NOT NULL,
  `products_id_product` INT NOT NULL,
  `amount` INT NOT NULL,
  PRIMARY KEY (`invoices_id_invoice`, `products_id_product`),
  INDEX `fk_invoices_has_products_products1_idx` (`products_id_product` ASC) VISIBLE,
  INDEX `fk_invoices_has_products_invoices1_idx` (`invoices_id_invoice` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_has_products_invoices1`
    FOREIGN KEY (`invoices_id_invoice`)
    REFERENCES `mydb`.`invoices` (`id_invoice`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_has_products_products1`
    FOREIGN KEY (`products_id_product`)
    REFERENCES `mydb`.`products` (`id_product`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

## [OBSOLETE] New diagram, V1
![er_model_v1](https://github.com/foivz/pop-app-backend/assets/11699688/c5e9c033-bad6-4184-ba44-5327ae9a4a1b)

### Things to dwell on

Please note two things:
- All IDs are INTs. It would be look a lot nicer to use UUIDs, but sequential integer autoincremented IDs are going to make setting up all things much faster and comfortable.
- All prices are INTs. That is to escape the precision error present in the previous application when dealing with these integer values. Double's shouldn't cause any trouble, but using integers is just 100% safe. Cents are the last two digits and the rest is euros/pop-app currency. So, a value stored as 1234 becomes 12.34 on the backend.

### SQL Code (V1)
```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`events`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`events` (
  `id_event` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `date_created` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `is_active` TINYINT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_event`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`stores`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`stores` (
  `id_store` INT NOT NULL AUTO_INCREMENT,
  `events_id_event` INT NOT NULL,
  `store_name` VARCHAR(255) NOT NULL,
  `balance` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_store`),
  INDEX `fk_stores_events1_idx` (`events_id_event` ASC) VISIBLE,
  CONSTRAINT `fk_stores_events1`
    FOREIGN KEY (`events_id_event`)
    REFERENCES `mydb`.`events` (`id_event`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`roles`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`roles` (
  `id_role` INT NOT NULL AUTO_INCREMENT,
  `role_name` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id_role`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`users` (
  `id_user` INT NOT NULL AUTO_INCREMENT,
  `roles_id_role` INT NOT NULL,
  `events_id_event` INT NULL,
  `stores_id_store` INT NULL,
  `name` VARCHAR(45) NOT NULL,
  `surname` VARCHAR(45) NOT NULL,
  `email` VARCHAR(45) NOT NULL,
  `username` VARCHAR(45) NOT NULL,
  `password_salt` NCHAR(32) NOT NULL,
  `password_hash` NCHAR(64) NOT NULL,
  `date_registered` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `balance` INT NOT NULL DEFAULT 0,
  `is_accepted` TINYINT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_user`),
  INDEX `fk_users_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  INDEX `fk_users_events1_idx` (`events_id_event` ASC) VISIBLE,
  INDEX `fk_users_roles1_idx` (`roles_id_role` ASC) VISIBLE,
  CONSTRAINT `fk_users_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_users_events1`
    FOREIGN KEY (`events_id_event`)
    REFERENCES `mydb`.`events` (`id_event`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_users_roles1`
    FOREIGN KEY (`roles_id_role`)
    REFERENCES `mydb`.`roles` (`id_role`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices` (
  `id_invoice` INT NOT NULL AUTO_INCREMENT,
  `stores_id_store` INT NOT NULL,
  `users_id_user` INT NOT NULL,
  `code` VARCHAR(8) NOT NULL,
  `date_issued` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `discount` INT NULL,
  `total` INT NOT NULL,
  PRIMARY KEY (`id_invoice`),
  INDEX `fk_invoices_stores1_idx` (`stores_id_store` ASC) VISIBLE,
  INDEX `fk_invoices_users1_idx` (`users_id_user` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_stores1`
    FOREIGN KEY (`stores_id_store`)
    REFERENCES `mydb`.`stores` (`id_store`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_users1`
    FOREIGN KEY (`users_id_user`)
    REFERENCES `mydb`.`users` (`id_user`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`products` (
  `id_product` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT NOT NULL,
  `image` VARCHAR(255) NULL,
  `price` INT NOT NULL,
  `quantity` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`id_product`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`packages`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`packages` (
  `id_package` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT NOT NULL,
  `image` VARCHAR(255) NULL,
  `discount_on_items` INT NOT NULL,
  `amount` INT NULL,
  PRIMARY KEY (`id_package`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`packages_has_products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`packages_has_products` (
  `packages_id_package` INT NOT NULL,
  `products_id_product` INT NOT NULL,
  PRIMARY KEY (`packages_id_package`, `products_id_product`),
  INDEX `fk_packages_has_products_products1_idx` (`products_id_product` ASC) VISIBLE,
  INDEX `fk_packages_has_products_packages1_idx` (`packages_id_package` ASC) VISIBLE,
  CONSTRAINT `fk_packages_has_products_packages1`
    FOREIGN KEY (`packages_id_package`)
    REFERENCES `mydb`.`packages` (`id_package`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_packages_has_products_products1`
    FOREIGN KEY (`products_id_product`)
    REFERENCES `mydb`.`products` (`id_product`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices_has_packages`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices_has_packages` (
  `invoices_id_invoice` INT NOT NULL,
  `packages_id_package` INT NOT NULL,
  `amount` INT NOT NULL,
  PRIMARY KEY (`invoices_id_invoice`, `packages_id_package`),
  INDEX `fk_invoices_has_packages_packages1_idx` (`packages_id_package` ASC) VISIBLE,
  INDEX `fk_invoices_has_packages_invoices1_idx` (`invoices_id_invoice` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_has_packages_invoices1`
    FOREIGN KEY (`invoices_id_invoice`)
    REFERENCES `mydb`.`invoices` (`id_invoice`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_has_packages_packages1`
    FOREIGN KEY (`packages_id_package`)
    REFERENCES `mydb`.`packages` (`id_package`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`invoices_has_products`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`invoices_has_products` (
  `invoices_id_invoice` INT NOT NULL,
  `products_id_product` INT NOT NULL,
  `amount` INT NOT NULL,
  PRIMARY KEY (`invoices_id_invoice`, `products_id_product`),
  INDEX `fk_invoices_has_products_products1_idx` (`products_id_product` ASC) VISIBLE,
  INDEX `fk_invoices_has_products_invoices1_idx` (`invoices_id_invoice` ASC) VISIBLE,
  CONSTRAINT `fk_invoices_has_products_invoices1`
    FOREIGN KEY (`invoices_id_invoice`)
    REFERENCES `mydb`.`invoices` (`id_invoice`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_invoices_has_products_products1`
    FOREIGN KEY (`products_id_product`)
    REFERENCES `mydb`.`products` (`id_product`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

```


## [OBSOLETE and TERRIBLE] Old diagram, leftover from the PHP days
![slika](https://github.com/foivz/pop-app-backend/assets/11699688/fd08fbf7-9406-450e-9d7c-288c3629cf16)