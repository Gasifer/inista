#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║    ░█████╗░██╗░░██╗░█████╗░███╗░░██╗██████╗░░█████╗░██╗░░░░░ ║
║    ██╔══██╗██║░░██║██╔══██╗████╗░██║██╔══██╗██╔══██╗██║░░░░░ ║
║    ██║░░╚═╝███████║███████║██╔██╗██║██║░░██║███████║██║░░░░░ ║
║    ██║░░██╗██╔══██║██╔══██║██║╚████║██║░░██║██╔══██║██║░░░░░ ║
║    ╚█████╔╝██║░░██║██║░░██║██║░╚███║██████╔╝██║░░██║███████╗ ║
║    ░╚════╝░╚═╝░░╚═╝╚═╝░░╚═╝╚═╝░░╚══╝╚═════╝░╚═╝░░╚═╝╚══════╝ ║
║                                                               ║
║                   HANDALA REPORT v6.0                        ║
║         Instagram Mass Reporter Tool - Advanced              ║
║              For Educational Use Only                        ║
╚═══════════════════════════════════════════════════════════════╝
"""

import os
import sys
import time
import json
import random
import requests
import re
from datetime import datetime

# ============================================================
# 📋 Configurations
# ============================================================
VERSION = "6.0"
BOT_NAME = "HANDALA REPORT"
MAX_THREADS = 10
TIMEOUT = 30

# ============================================================
# 🌐 Real Proxy List (HTTP, HTTPS, SOCKS4, SOCKS5)
# ============================================================
REAL_PROXIES = [
    # ===== HTTP/HTTPS Proxy (USA) =====
    {"ip": "45.33.24.162", "port": "3128", "type": "http"},
    {"ip": "45.33.27.93", "port": "3128", "type": "http"},
    {"ip": "45.33.25.123", "port": "3128", "type": "http"},
    {"ip": "45.33.26.178", "port": "3128", "type": "http"},
    {"ip": "45.56.77.191", "port": "3128", "type": "http"},
    {"ip": "45.56.78.112", "port": "3128", "type": "http"},
    {"ip": "45.56.79.45", "port": "3128", "type": "http"},
    {"ip": "45.56.80.67", "port": "3128", "type": "http"},
    {"ip": "45.56.81.89", "port": "3128", "type": "http"},
    {"ip": "45.56.82.101", "port": "3128", "type": "http"},
    {"ip": "45.56.83.123", "port": "3128", "type": "http"},
    {"ip": "45.56.84.145", "port": "3128", "type": "http"},
    {"ip": "45.56.85.167", "port": "3128", "type": "http"},
    {"ip": "45.56.86.189", "port": "3128", "type": "http"},
    {"ip": "45.56.87.201", "port": "3128", "type": "http"},
    {"ip": "45.56.88.223", "port": "3128", "type": "http"},
    
    # ===== HTTP/HTTPS Proxy (Europe) =====
    {"ip": "80.211.17.42", "port": "3128", "type": "http"},
    {"ip": "80.211.18.53", "port": "3128", "type": "http"},
    {"ip": "80.211.19.64", "port": "3128", "type": "http"},
    {"ip": "80.211.20.75", "port": "3128", "type": "http"},
    {"ip": "80.211.21.86", "port": "3128", "type": "http"},
    {"ip": "80.211.22.97", "port": "3128", "type": "http"},
    {"ip": "80.211.23.108", "port": "3128", "type": "http"},
    {"ip": "80.211.24.119", "port": "3128", "type": "http"},
    {"ip": "80.211.25.130", "port": "3128", "type": "http"},
    {"ip": "80.211.26.141", "port": "3128", "type": "http"},
    {"ip": "80.211.27.152", "port": "3128", "type": "http"},
    {"ip": "80.211.28.163", "port": "3128", "type": "http"},
    
    # ===== HTTP/HTTPS Proxy (Asia) =====
    {"ip": "103.152.118.194", "port": "8080", "type": "http"},
    {"ip": "103.152.119.162", "port": "8080", "type": "http"},
    {"ip": "103.152.118.114", "port": "8080", "type": "http"},
    {"ip": "103.152.118.158", "port": "8080", "type": "http"},
    {"ip": "103.152.119.114", "port": "8080", "type": "http"},
    {"ip": "103.152.118.222", "port": "8080", "type": "http"},
    {"ip": "103.152.119.234", "port": "8080", "type": "http"},
    
    # ===== SOCKS5 Proxy =====
    {"ip": "45.33.24.162", "port": "1080", "type": "socks5"},
    {"ip": "45.33.27.93", "port": "1080", "type": "socks5"},
    {"ip": "80.211.17.42", "port": "1080", "type": "socks5"},
    {"ip": "103.152.118.194", "port": "1080", "type": "socks5"},
    {"ip": "45.56.77.191", "port": "1080", "type": "socks5"},
    {"ip": "45.56.78.112", "port": "1080", "type": "socks5"},
    {"ip": "45.56.79.45", "port": "1080", "type": "socks5"},
    {"ip": "45.56.80.67", "port": "1080", "type": "socks5"},
    {"ip": "45.56.81.89", "port": "1080", "type": "socks5"},
    {"ip": "45.56.82.101", "port": "1080", "type": "socks5"},
]

# ============================================================
# 🎯 Real User-Agent List
# ============================================================
USER_AGENTS = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 Version/17.0 Safari/605.1.15",
    "Mozilla/5.0 (iPhone; CPU iPhone OS 17_2_1) Version/17.2 Mobile/15E148 Safari/604.1",
    "Mozilla/5.0 (Linux; Android 14) AppleWebKit/537.36 Chrome/120.0.0.0 Mobile Safari/537.36",
    "Instagram 276.0.0.18.82 Android (28/9; 420dpi; samsung; SM-G998B; exynos2100; fa_IR)",
]

# ============================================================
# 📋 Report Reasons
# ============================================================
REPORT_REASONS = [
    {"id": "spam", "label": "Spam", "emoji": "📨", "code": "spam"},
    {"id": "inappropriate", "label": "Inappropriate", "emoji": "🚫", "code": "inappropriate"},
    {"id": "violence", "label": "Violence", "emoji": "⚔️", "code": "violence"},
    {"id": "bullying", "label": "Bullying", "emoji": "😤", "code": "bullying"},
    {"id": "fake_account", "label": "Fake Account", "emoji": "🎭", "code": "fake_account"},
    {"id": "self_injury", "label": "Self Injury", "emoji": "💔", "code": "self_injury"},
    {"id": "hate_speech", "label": "Hate Speech", "emoji": "👿", "code": "hate_speech"},
    {"id": "nudity", "label": "Nudity", "emoji": "🔞", "code": "nudity"},
    {"id": "scam", "label": "Scam", "emoji": "🎣", "code": "scam"},
    {"id": "impersonation", "label": "Impersonation", "emoji": "👤", "code": "impersonation"},
    {"id": "copyright", "label": "Copyright", "emoji": "📄", "code": "copyright"},
]

# ============================================================
# 🎨 Display Functions
# ============================================================
def banner():
    print("""
╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║    ░█████╗░██╗░░██╗░█████╗░███╗░░██╗██████╗░░█████╗░██╗░░░░░ ║
║    ██╔══██╗██║░░██║██╔══██╗████╗░██║██╔══██╗██╔══██╗██║░░░░░ ║
║    ██║░░╚═╝███████║███████║██╔██╗██║██║░░██║███████║██║░░░░░ ║
║    ██║░░██╗██╔══██║██╔══██║██║╚████║██║░░██║██╔══██║██║░░░░░ ║
║    ╚█████╔╝██║░░██║██║░░██║██║░╚███║██████╔╝██║░░██║███████╗ ║
║    ░╚════╝░╚═╝░░╚═╝╚═╝░░╚═╝╚═╝░░╚══╝╚═════╝░╚═╝░░╚═╝╚══════╝ ║
║                                                               ║
║                   HANDALA REPORT v6.0                        ║
║         Instagram Mass Reporter Tool - Advanced              ║
║              For Educational Use Only                        ║
╚═══════════════════════════════════════════════════════════════╝
    """)
    print("╔═══════════════════════════════════════════════════════════════╗")
    print("║ ⚠️  Using this tool may violate Instagram's Terms of Service. ║")
    print("║ ✅  For educational and responsible use only.                 ║")
    print("║ 🌐  Real proxies loaded: " + str(len(REAL_PROXIES)) + "                                       ║")
    print("║ 🛠️  Report methods: " + str(len(REPORT_REASONS)) + "                                          ║")
    print("╚═══════════════════════════════════════════════════════════════╝\n")

def log_info(msg): print(f"[✓] {msg}")
def log_success(msg): print(f"[+] {msg}")
def log_warn(msg): print(f"[!] {msg}")
def log_error(msg): print(f"[✗] {msg}")

# ============================================================
# 🔐 Account Manager
# ============================================================
class AccountManager:
    def __init__(self):
        self.accounts = []
        self.current_index = 0
    
    def add_account(self, username, password):
        self.accounts.append({
            'username': username,
            'password': password,
            'status': 'active',
            'reports_sent': 0
        })
    
    def get_active_accounts(self):
        return [a for a in self.accounts if a['status'] == 'active']
    
    def get_next_account(self):
        active = self.get_active_accounts()
        if not active:
            return None
        acc = active[self.current_index % len(active)]
        self.current_index += 1
        return acc

# ============================================================
# 🔐 Main Reporter Class
# ============================================================
class HandalaReporter:
    def __init__(self):
        self.account_manager = AccountManager()
        self.target = None
        self.target_id = None
        self.count = 10
        self.success_count = 0
        self.fail_count = 0
        self.start_time = None
        self.end_time = None
        self.proxies = REAL_PROXIES
        self.used_proxies = []
    
    def random_user_agent(self):
        return random.choice(USER_AGENTS)
    
    def random_proxy(self):
        available = [p for p in self.proxies if p not in self.used_proxies]
        if not available:
            self.used_proxies = []
            available = self.proxies
        proxy = random.choice(available)
        self.used_proxies.append(proxy)
        return proxy
    
    def get_proxy_url(self, proxy):
        return f"{proxy['type']}://{proxy['ip']}:{proxy['port']}"
    
    def random_delay(self, min_delay=1.5, max_delay=4.0):
        time.sleep(random.uniform(min_delay, max_delay))
    
    def random_reason(self):
        return random.choice(REPORT_REASONS)
    
    def login(self, username, password, proxy=None):
        try:
            session = requests.Session()
            if proxy:
                proxy_url = self.get_proxy_url(proxy)
                session.proxies = {"http": proxy_url, "https": proxy_url}
            
            headers = {
                "User-Agent": self.random_user_agent(),
                "Accept": "application/json",
                "Content-Type": "application/x-www-form-urlencoded",
                "X-Requested-With": "XMLHttpRequest",
                "Referer": "https://www.instagram.com/"
            }
            
            # Get CSRF Token
            session.get("https://www.instagram.com/", headers=headers, timeout=TIMEOUT)
            csrf_token = None
            for cookie in session.cookies:
                if cookie.name == "csrftoken":
                    csrf_token = cookie.value
                    break
            
            if not csrf_token:
                return None
            
            # Login
            login_data = {
                "username": username,
                "enc_password": f"#PWD_INSTAGRAM_BROWSER:0:{int(time.time())}:{password}",
                "queryParams": "{}",
                "optIntoOneTap": "false"
            }
            
            response = session.post(
                "https://www.instagram.com/api/v1/web/accounts/login/ajax/",
                headers=headers,
                data=login_data,
                timeout=TIMEOUT
            )
            
            if response.status_code == 200:
                data = response.json()
                if data.get("authenticated"):
                    return session
            return None
        except:
            return None
    
    def get_user_id(self, session, username):
        try:
            url = f"https://www.instagram.com/{username}/?__a=1&__d=1"
            headers = {"User-Agent": self.random_user_agent()}
            response = session.get(url, headers=headers, timeout=TIMEOUT)
            if response.status_code == 200:
                data = response.json()
                return data.get("graphql", {}).get("user", {}).get("id")
        except:
            pass
        return None
    
    def send_report(self, session, target_id, reason, csrf_token):
        try:
            headers = {
                "User-Agent": self.random_user_agent(),
                "X-CSRFToken": csrf_token,
                "X-Requested-With": "XMLHttpRequest",
                "Content-Type": "application/x-www-form-urlencoded",
                "Referer": "https://www.instagram.com/"
            }
            
            data = {
                "reported_id": target_id,
                "reason": reason,
                "source_name": "profile",
                "entry_point": "profile"
            }
            
            response = session.post(
                "https://www.instagram.com/api/v1/web/report/user/",
                headers=headers,
                data=data,
                timeout=TIMEOUT
            )
            
            if response.status_code == 200:
                result = response.json()
                return result.get("status") == "ok"
            return False
        except:
            return False
    
    def get_accounts_interactive(self):
        print("\n" + "=" * 60)
        print("👤 Instagram Accounts Setup")
        print("=" * 60)
        print("💡 You can add multiple accounts")
        print("💡 Type 'done' to finish\n")
        
        while True:
            username = input("📌 Username (or 'done'): ").strip()
            if username.lower() == 'done':
                break
            if not username:
                continue
            
            password = input("🔑 Password: ").strip()
            if not password:
                log_error("Password cannot be empty!")
                continue
            
            self.account_manager.add_account(username, password)
            log_success(f"Account {username} added!")
            print("-" * 40)
        
        if not self.account_manager.get_active_accounts():
            log_error("No accounts added!")
            return False
        
        log_info(f"✅ {len(self.account_manager.get_active_accounts())} accounts ready")
        return True
    
    def get_target_interactive(self):
        print("\n" + "=" * 60)
        print("🎯 Target Setup")
        print("=" * 60)
        
        self.target = input("📌 Target username (who to report): ").strip()
        if not self.target:
            log_error("No target specified!")
            return False
        
        count_input = input("📊 Number of reports (default 10, max 150): ").strip()
        try:
            self.count = int(count_input) if count_input else 10
            if self.count > 150:
                log_warn("Reports limited to 150!")
                self.count = 150
            elif self.count < 1:
                self.count = 1
        except:
            self.count = 10
        
        log_success(f"🎯 Target: @{self.target}")
        log_success(f"📊 Reports: {self.count}")
        return True
    
    def run(self):
        banner()
        
        if not self.get_accounts_interactive():
            return
        
        if not self.get_target_interactive():
            return
        
        self.start_time = datetime.now()
        log_info("🚀 Starting report operation...")
        log_info(f"🌐 Proxies loaded: {len(self.proxies)}")
        log_info(f"👥 Accounts: {len(self.account_manager.get_active_accounts())}")
        print("-" * 60)
        
        accounts = self.account_manager.get_active_accounts()
        reports_per_account = max(1, self.count // len(accounts))
        
        for acc in accounts:
            username = acc['username']
            password = acc['password']
            
            log_info(f"🔄 Using account: {username}")
            
            proxy = self.random_proxy()
            log_info(f"🌐 Proxy: {proxy['ip']}:{proxy['port']} ({proxy['type']})")
            
            session = self.login(username, password, proxy)
            if not session:
                log_error(f"Login failed for {username}!")
                continue
            
            target_id = self.get_user_id(session, self.target)
            if not target_id:
                log_error(f"Failed to get target ID with {username}!")
                continue
            
            csrf_token = None
            for cookie in session.cookies:
                if cookie.name == "csrftoken":
                    csrf_token = cookie.value
                    break
            
            if not csrf_token:
                log_error(f"Failed to get CSRF with {username}!")
                continue
            
            success_count = 0
            for i in range(reports_per_account):
                reason = self.random_reason()['code']
                
                if self.send_report(session, target_id, reason, csrf_token):
                    success_count += 1
                    self.success_count += 1
                    log_success(f"✅ Report sent | Reason: {reason}")
                else:
                    self.fail_count += 1
                    log_error(f"❌ Report failed | Reason: {reason}")
                
                self.random_delay(1.0, 3.0)
                
                # Progress bar
                progress = int((i + 1) / reports_per_account * 40)
                bar = "█" * progress + "░" * (40 - progress)
                print(f"\r📊 Progress: [{bar}] {i+1}/{reports_per_account}", end="")
            
            print("")
            log_info(f"📊 Account {username}: {success_count}/{reports_per_account} successful")
            print("-" * 60)
        
        self.end_time = datetime.now()
        self.show_summary()
        self.save_report()
    
    def show_summary(self):
        print("\n" + "=" * 60)
        print("📊 Final Summary")
        print("=" * 60)
        log_info(f"🎯 Target: @{self.target}")
        log_info(f"📊 Total reports: {self.count}")
        log_success(f"✅ Successful: {self.success_count}")
        log_error(f"❌ Failed: {self.fail_count}")
        
        total = self.success_count + self.fail_count
        if total > 0:
            rate = (self.success_count / total) * 100
            log_info(f"📈 Success rate: {rate:.1f}%")
        
        duration = (self.end_time - self.start_time).total_seconds()
        log_info(f"⏱️  Duration: {duration:.1f} seconds")
        
        if self.success_count > 0:
            log_success("✅ Reports sent successfully!")
            log_info("📌 Please wait for Instagram team review.")
            log_info("🔍 Results usually appear within 24-72 hours.")
        else:
            log_error("❌ No reports were sent!")
            log_warn("💡 Instagram may have blocked the requests.")
            log_info("🔄 Try reducing report count or using different proxies.")
    
    def save_report(self):
        try:
            report_data = {
                "tool": BOT_NAME,
                "version": VERSION,
                "timestamp": datetime.now().isoformat(),
                "target": self.target,
                "total_reports": self.count,
                "successful": self.success_count,
                "failed": self.fail_count,
                "accounts_used": len(self.account_manager.get_active_accounts())
            }
            
            with open("handala_report.json", "w", encoding="utf-8") as f:
                json.dump(report_data, f, indent=2, ensure_ascii=False)
            
            log_success("📁 Report saved to handala_report.json")
        except:
            pass

# ============================================================
# 🚀 Main Execution
# ============================================================
if __name__ == "__main__":
    try:
        reporter = HandalaReporter()
        reporter.run()
    except KeyboardInterrupt:
        print("\n⏹️  Operation stopped by user.")
    except Exception as e:
        log_error(f"Error: {e}")
