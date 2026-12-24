# Reliable File Transfer over UDP

A Python command-line application that transfers files reliably over UDP. It adds connection setup, acknowledgements, retransmission and a Go-Back-N sliding window on top of a protocol that provides none of them.

The client and server are both in [`application.py`](application.py), which uses only the Python standard library.

## Features

- Three-way handshake to open a connection (SYN, SYN-ACK, ACK)
- Go-Back-N sliding window with cumulative acknowledgements
- Retransmission after a 400 ms timeout
- FIN and FIN-ACK exchange to close the connection
- Simulated packet loss for testing
- Timestamped log of packets, acknowledgements and retransmissions
- Throughput measurement after each transfer

## Quick start

You need Python 3. Clone the repository:

```bash
git clone https://github.com/hibaanabih/Reliable_File-Transfer_over-UDP.git
cd Reliable_File-Transfer_over-UDP
```

Start the server in one terminal:

```bash
python3 application.py -s -i 127.0.0.1 -p 8080
```

Start the client in another terminal, using any file you want to send:

```bash
python3 application.py -c -i 127.0.0.1 -p 8080 -f Photo.jpg -w 5
```

The server saves the result as `received_file.jpg` in its current folder, then exits. The name is always the same, so rename the file if you send something other than a JPG.

## Options

| Option | Used by | Description | Default |
|---|---|---|---|
| `-s`, `--server` | Server | Run as server | |
| `-c`, `--client` | Client | Run as client | |
| `-i`, `--ip` | Both | IP address of the server | `127.0.0.1` |
| `-p`, `--port` | Both | Port number | `8088` |
| `-f`, `--file` | Client | File to send (required) | |
| `-w`, `--window` | Client | Window size in packets, limited to 15 by the server | `3` |
| `-d`, `--discard` | Server | Sequence number of one packet to drop once | Off |

## Testing packet loss

Start the server with `-d` to drop a packet on purpose:

```bash
python3 application.py -s -i 127.0.0.1 -p 8080 -d 8
```

Then run the client as usual. The server drops packet 8 and does not accept the packets after it. The client times out, resends the whole window from packet 8, and the transfer continues.

## Running in Mininet

The application can also run between two Mininet hosts. The topology file is not included in this repository, so use your own. This example assumes it is called `simple-topo.py`:

1. Start the topology: `sudo python3 simple-topo.py`
2. Open a terminal for each host: `xterm h1 h2`
3. Find the IP address of `h2` by running `ifconfig` on it, for example `10.0.1.2`
4. Start the server on `h2`: `python3 application.py -s -i 10.0.1.2 -p 8080`
5. Start the client on `h1`: `python3 application.py -c -i 10.0.1.2 -p 8080 -f Photo.jpg -w 5`

## How it works

Each packet is up to 1000 bytes: an 8-byte header and up to 992 bytes of data. The header has four 16-bit fields:

| Field | Purpose |
|---|---|
| Sequence number | Identifies the data packet, starting at 1 |
| Acknowledgement number | Last packet received in order |
| Flags | SYN, ACK and FIN |
| Receiver window | Number of packets the server allows in flight |

The client keeps up to one window of unacknowledged packets in flight. The server accepts packets only in order, and each acknowledgement confirms everything up to that number. If no acknowledgement arrives in time, the client resends every unacknowledged packet in the window.

## Known limitations

- Lost data packets are recovered, but the transfer can hang if certain control packets are lost: the final handshake ACK, the last data ACK or the FIN-ACK.
- Files can be at most about 65 MB, because sequence numbers are 16-bit and do not wrap around.
- The server handles one client and one file, then exits.
- There is no integrity check beyond the UDP checksum, and no encryption.

## Development

Developed locally in Visual Studio Code and uploaded to GitHub afterwards, so the commit history does not show the full development process.

## Author

Hiba Nabih
