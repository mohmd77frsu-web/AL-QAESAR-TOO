# AL-QAESAR-TOO
#!/bin/bash

# Color definitions for professional terminal styling
GREEN='\033[0;32m'
RED='\033[0;31m'
CYAN='\033[0;36m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
YELLOW='\033[1;33m'
BG_GREEN='\033[42;1;30m'
BG_YELLOW='\033[43;1;30m'
NC='\033[0m' # No Color

# 1. Function to display the elite hacker welcome banner
function show_welcome_banner() {
    clear
    # Al-Qaesar Large Text Header
    echo -e "${CYAN}   █████╗ ██╗      ██████╗  █████╗ ███████╗███████╗ █████╗ ██████╗   ${NC}"
    echo -e "${CYAN}  ██╔══██╗██║     ██╔═══██╗██╔══██╗██╔════╝██╔════╝██╔══██╗██╔══██╗  ${NC}"
    echo -e "${CYAN}  ███████║██║     ██║   ██║███████║█████╗  ███████╗███████║██████╔╝  ${NC}"
    echo -e "${CYAN}  ██╔══██║██║     ██║   ██║██╔══██║██╔══╝  ╚════██║██╔══██║██╔══██╗  ${NC}"
    echo -e "${CYAN}  ██║  ██║███████╗╚██████╔╝██║  ██║███████╗███████║██║  ██║██║  ██║  ${NC}"
    echo -e "${CYAN}  ╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝  ${NC}"
    
    # Advanced Visual Layout inspired by image 2095.jpg
    echo -e "${BLUE}========================================================================${NC}"
    echo -e "          ${BG_GREEN}       AL-QAESAR AL-YAMANI TOOL       ${NC}"
    echo -e "          ${BG_YELLOW}     Advanced Network Analysis System   ${NC}"
    echo -e "${BLUE}========================================================================${NC}"
    echo -e "  ${GREEN}[ MOBILE PHONE ]${NC}         ${CYAN}[ RADIO SIGNALS ]${NC}         ${GREEN}[ MOBILE TOWER ]${NC}"
    echo -e "  +--------------+               ( ( (               +--------------+"
    echo -e "  |  [SIM Card]  |==============>>>>>==============>>|     ||||     |"
    echo -e "  |              |<<<<<==============<<<<<===========|     ||||     |"
    echo -e "  |     (o)      |               ) ) )               |    /    \\    |"
    echo -e "  +--------------+                                   +--------------+"
    echo -e "  ----------------------------------------------------------------------"
    echo -e "                                             ${PURPLE}[ INTERNET NETWORK / CLOUD ]${NC}"
    echo -e "                                             +-------------------------+"
    echo -e "                                             |     INTERNET SERVER     |"
    echo -e "                                             |       [=========]       |"
    echo -e "                                             |        [WEBSITE]        |"
    echo -e "                                             +-------------------------+"
    echo -e "${BLUE}========================================================================${NC}"
    echo -e "  ${YELLOW}[+] OWNER:${NC} AL-QAESAR AL-YAMANI        ${YELLOW}[+] SHELL:${NC} BASH POWERED"
    echo -e "  ${YELLOW}[+] SYSTEM:${NC} ONLINE                    ${YELLOW}[+] STATUS:${NC} KING OF TERMUX"
    echo -e "${BLUE}========================================================================${NC}"
    echo ""
}

# 2. Main execution loop handling all 50 tools from the interface
while true; do
    show_welcome_banner
    echo -e "${GREEN}--- Available Cyber Security Tools & Scripts (50 Tools) ---${NC}"
    echo ""
    echo -e "${YELLOW}[01]${NC} Nmap (Advanced Network Mapper)                     ${YELLOW}[02]${NC} Masscan (Ultra-fast TCP Port Scanner)"
    echo -e "${YELLOW}[03]${NC} ZMap (Internet-wide Network Scanner)               ${YELLOW}[04]${NC} Hping3 (Custom TCP/IP Packet Crafting)"
    echo -e "${YELLOW}[05]${NC} Tshark (Terminal Wireshark Analyzer)               ${YELLOW}[06]${NC} Arp-scan (Local Subnet Device Discovery)"
    echo -e "${YELLOW}[07]${NC} Netcat (The TCP/IP Swiss Army Knife)              ${YELLOW}[08]${NC} 2Phisher (Automated Phishing Suite)"
    echo -e "${YELLOW}[09]${NC} SocialFish (Phishing & Credential Testing)         ${YELLOW}[10]${NC} PyPhisher (Modern Advanced Phishing Tool)"
    echo -e "${YELLOW}[11]${NC} MaxPhisher (All-in-one Link Phishing Kit)          ${YELLOW}[12]${NC} CamHacker (Camera Shot Link Simulator)"
    echo -e "${YELLOW}[13]${NC} Seeker (Accurate GPS Location OSINT)               ${YELLOW}[14]${NC} SayCheese (Target Webcam Capture)"
    echo -e "${YELLOW}[15]${NC} TrackUrl (Ngrok Webhook Tunnel Link Wrapper)       ${YELLOW}[16]${NC} Sqlmap (Automated SQL Injection & DB Takeover)"
    echo -e "${YELLOW}[17]${NC} Nikto (CGI and Vulnerability Web Scanner)          ${YELLOW}[18]${NC} WPScan (WordPress Security Auditor)"
    echo -e "${YELLOW}[19]${NC} Dirsearch (Web Directory & Path Brute-Forcer)      ${YELLOW}[20]${NC} Commix (Automated Command Injection)"
    echo -e "${YELLOW}[21]${NC} WhatWeb (Web Server Technology Fingerprinter)      ${YELLOW}[22]${NC} Gobuster (DNS, VHost, and Directory Buster)"
    echo -e "${YELLOW}[23]${NC} Xren (Cross-Site Scripting Finder)                 ${YELLOW}[24]${NC} PhoneInfoga (Global Phone Intelligence)"
    echo -e "${YELLOW}[25]${NC} Sublist3r (Fast Subdomain Enumeration Tool)        ${YELLOW}[26]${NC} TheHarvester (Scrape Emails & Names)"
    echo -e "${YELLOW}[27]${NC} Sherlock (Hunt Social Media Accounts)              ${YELLOW}[28]${NC} Amass (In-depth Network Mapping Engine)"
    echo -e "${YELLOW}[29]${NC} Infoga (Email Information Gatherer)                ${YELLOW}[30]${NC} OSINT-Spy (Comprehensive Analysis)"
    echo -e "${YELLOW}[31]${NC} TikTok-Report-Bot (Account Integrity Auto-Check)   ${YELLOW}[32]${NC} Hydra (Fast Parallel Login Cracker)"
    echo -e "${YELLOW}[33]${NC} John the Ripper (Multi-format Password Cracker)    ${YELLOW}[34]${NC} Hashcat (Advanced GPU/CPU Password Recovery)"
    echo -e "${YELLOW}[35]${NC} Crunch (Custom Wordlist & Password Generator)      ${YELLOW}[36]${NC} Medusa (Parallel Modular Auth Auditor)"
    echo -e "${YELLOW}[37]${NC} Cupp (Common User Passwords Profiler)              ${YELLOW}[38]${NC} Ncrack (High-speed Network Auth Auditing)"
    echo -e "${YELLOW}[39]${NC} Metasploit Framework Automated Deployment          ${YELLOW}[40]${NC} Apktool (Reverse Engineering Android Apps)"
    echo -e "${YELLOW}[41]${NC} Bytecode-Viewer (APK Java Source Decompiler)       ${YELLOW}[42]${NC} Routersploit (Exploitation Framework for IoT)"
    echo -e "${YELLOW}[43]${NC} Spaghetti (Web Application Security Assessor)       ${YELLOW}[44]${NC} Wifite2 (Automated Wireless Attack Suite)"
    echo -e "${YELLOW}[45]${NC} Tool-X (Universal Termux Multi-Tool Installer)     ${YELLOW}[46]${NC} Core Update: Run pkg update && pkg upgrade"
    echo -e "${YELLOW}[47]${NC} Core Libs: Install pip, pip3 & python-dev          ${YELLOW}[48]${NC} Core Nets: Install curl, wget, git, dnsutils"
    echo -e "${YELLOW}[49]${NC} Core Mirror: Launch Repository Mirror Manager       ${YELLOW}[50]${NC} Core Purge: Clear broken system caches"
    echo ""
    echo -e "${PURPLE}[88] Set Al-Qaesar Interface as Default Termux Startup Welcome Banner${NC}"
    echo -e "${RED}[00] Exit Suite${NC}"
    echo ""
    
    read -p "Al-Qaesar >> Enter choice [00-50 / 88]: " choice

    case $choice in
        01) echo "Executing Nmap...";;
        02) echo "Executing Masscan...";;
        03) echo "Executing ZMap...";;
        04) echo "Executing Hping3...";;
        05) echo "Executing Tshark...";;
        06) echo "Executing Arp-scan...";;
        07) echo "Executing Netcat...";;
        08) echo "Executing 2Phisher...";;
        09) echo "Executing SocialFish...";;
        10) echo "Executing PyPhisher...";;
        11) echo "Executing MaxPhisher...";;
        12) echo "Executing CamHacker...";;
        13) echo "Executing Seeker...";;
        14) echo "Executing SayCheese...";;
        15) echo "Executing TrackUrl...";;
        16) echo "Executing Sqlmap...";;
        17) echo "Executing Nikto...";;
        18) echo "Executing WPScan...";;
        19) echo "Executing Dirsearch...";;
        20) echo "Executing Commix...";;
        21) echo "Executing WhatWeb...";;
        22) echo "Executing Gobuster...";;
        23) echo "Executing Xren...";;
        24) echo "Executing PhoneInfoga...";;
        25) echo "Executing Sublist3r...";;
        26) echo "Executing TheHarvester...";;
        27) echo "Executing Sherlock...";;
        28) echo "Executing Amass...";;
        29) echo "Executing Infoga...";;
        30) echo "Executing OSINT-Spy...";;
        31) echo "Executing TikTok-Report-Bot...";;
        32) echo "Executing Hydra...";;
        33) echo "Executing John the Ripper...";;
        34) echo "Executing Hashcat...";;
        35) echo "Executing Crunch...";;
        36) echo "Executing Medusa...";;
        37) echo "Executing Cupp...";;
        38) echo "Executing Ncrack...";;
        39) echo "Executing Metasploit Framework Deployment...";;
        40) echo "Executing Apktool...";;
        41) echo "Executing Bytecode-Viewer...";;
        42) echo "Executing Routersploit...";;
        43) echo "Executing Spaghetti...";;
        44) echo "Executing Wifite2...";;
        45) echo "Executing Tool-X...";;
        46) 
            echo "Updating Termux Packages..."
            pkg update && pkg upgrade -y
            ;;
        47) 
            echo "Installing Python Components..."
            pkg install python python-dev -y && pip install --upgrade pip
            ;;
        48) 
            echo "Installing Core Networking Utilities..."
            pkg install curl wget git dnsutils -y
            ;;
        49) 
            echo "Launching Termux Repository Mirror Manager..."
            termux-change-repo
            ;;
        50) 
            echo "Purging temporary caches and broken files..."
            apt clean && apt autoremove -y
            ;;
        88)
            echo "Configuring environment to load Al-Qaesar Banner at startup..."
            SCRIPT_PATH=$(realpath "$0")
            if ! grep -q "$SCRIPT_PATH" ~/.bashrc; then
                echo "bash $SCRIPT_PATH" >> ~/.bashrc
                echo -e "${GREEN}[+] Success! Your custom security interface will now open automatically every time you launch Termux.${NC}"
            else
                echo -e "${YELLOW}[!] Setup already initialized. The script is already integrated with your shell.${NC}"
            fi
            ;;
        00) 
            echo -e "${RED}Exiting Suite. Goodbye!${NC}"
            exit 0
            ;;
        *) 
            echo -e "${RED}Invalid Selection! Please try again.${NC}"
            ;;
    esac
    
    echo -e "\nPress [Enter] to go back to the menu..."
    read
done
