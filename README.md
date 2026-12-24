# RAFFZ CAR

A car rental website for RAFFZ CAR built with PHP and MySQL. It is the first project by RAFFZ Tech and is integrated with the Midtrans payment gateway.

## Features

- Car list and booking form
- Rental with or without a driver
- Payment through Midtrans Snap
- Booking status and history
- Admin panel for managing cars, drivers, and bookings

## Tech Stack

- PHP
- MySQL
- Midtrans (sandbox mode)
- HTML, CSS, and JavaScript

## Project Structure

| Path | Contents |
|---|---|
| `Homepage, Listmobil, Kontak, Aboutpage` | Public pages |
| `HalamanSewa, HalamanPembayaran` | Booking and payment |
| `StatusPemesananRiwayat` | Status and history |
| `Admin` | Admin panel |
| `midtrans` | Midtrans library for PHP |

## Getting Started

Prerequisites: PHP and MySQL, for example through XAMPP.

1. Place the repository inside the `htdocs` folder.
2. Create a `rental_mobil` database, then import `rental_mobil (7).sql`. The connection is configured in `Admin/config/config.php`.
3. Start Apache and MySQL.
4. Open `http://localhost/raffzcar-website/` in a browser.

## Notes

- Some code refers to the folder `admin`, while the actual folder name is `Admin`. This makes no difference on Windows but causes errors on Linux.

## License

Copyright (c) 2024 RAFFZ Project. All rights reserved. See [LICENSE](LICENSE). Contact: [Rifki Aditya Hariyanto](https://github.com/rifkihariyanto25).
