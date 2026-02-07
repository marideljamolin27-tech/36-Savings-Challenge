import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { motion } from "framer-motion";
import { PiggyBank, Mail, Lock, ArrowRight, Plus } from "lucide-react";

export default function SavingsApp() {
  const [screen, setScreen] = useState("login");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [filledNumbers, setFilledNumbers] = useState([]);

  const numbers = Array.from({ length: 36 }, (_, i) => i + 1);

  const totalSavings = filledNumbers.reduce((a, b) => a + b, 0);

  function toggleNumber(n) {
    setFilledNumbers((prev) =>
      prev.includes(n) ? prev.filter((x) => x !== n) : [...prev, n]
    );
  }

  return (
    <div className="min-h-screen w-full">
      {screen === "login" && (
        <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-purple-600 to-purple-900 p-4">
          <motion.div
            initial={{ opacity: 0, y: 30 }}
            animate={{ opacity: 1, y: 0 }}
            className="w-full max-w-md"
          >
            <Card className="rounded-2xl shadow-xl">
              <CardContent className="p-8 space-y-6">
                <div className="text-center space-y-3">
                  <div className="mx-auto w-16 h-16 rounded-full bg-purple-600 flex items-center justify-center text-white">
                    <PiggyBank />
                  </div>
                  <h1 className="text-2xl font-bold">36savingschallenge</h1>
                  <p className="text-sm text-muted-foreground">
                    Your goal savings companion
                  </p>
                </div>

                <Tabs defaultValue="login" className="w-full">
                  <TabsList className="grid grid-cols-2 w-full">
                    <TabsTrigger value="login">Login</TabsTrigger>
                    <TabsTrigger value="signup">Sign Up</TabsTrigger>
                  </TabsList>
                </Tabs>

                <div className="space-y-4">
                  <div className="relative">
                    <Mail className="absolute left-3 top-3 h-4 w-4 text-gray-400" />
                    <Input
                      placeholder="Email address"
                      className="pl-10 rounded-xl"
                      value={email}
                      onChange={(e) => setEmail(e.target.value)}
                    />
                  </div>

                  <div className="relative">
                    <Lock className="absolute left-3 top-3 h-4 w-4 text-gray-400" />
                    <Input
                      type="password"
                      placeholder="Password"
                      className="pl-10 rounded-xl"
                      value={password}
                      onChange={(e) => setPassword(e.target.value)}
                    />
                  </div>

                  <Button
                    className="w-full rounded-xl text-base py-6 bg-gradient-to-r from-purple-600 to-purple-800"
                    onClick={() => setScreen("dashboard")}
                  >
                    Login <ArrowRight className="ml-2 h-4 w-4" />
                  </Button>

                  <div className="text-center text-sm">
                    <button className="underline">Forgot password?</button>
                  </div>

                  <div className="text-center text-sm">
                    Don’t have an account?{" "}
                    <button className="underline">Sign up free</button>
                  </div>
                </div>
              </CardContent>
            </Card>
          </motion.div>
        </div>
      )}

      {screen === "dashboard" && (
        <div className="min-h-screen bg-gray-50 p-4">
          <div className="max-w-3xl mx-auto space-y-6">
            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              className="flex items-center justify-between"
            >
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-teal-500 text-white flex items-center justify-center">
                  <PiggyBank />
                </div>
                <div>
                  <h2 className="font-bold text-lg">36savingschallenge</h2>
                  <p className="text-sm text-muted-foreground">{email}</p>
                </div>
              </div>
            </motion.div>

            <p className="text-center text-sm text-muted-foreground">
              Tap a number to roll your goal savings
            </p>

            <Card className="rounded-2xl shadow-sm">
              <CardContent className="p-6 grid grid-cols-3 gap-4 text-center">
                <div>
                  <p className="text-sm text-muted-foreground">Total Savings</p>
                  <p className="text-xl font-bold">₱{totalSavings}</p>
                </div>
                <div>
                  <p className="text-sm text-muted-foreground">Numbers Filled</p>
                  <p className="text-xl font-bold">
                    {filledNumbers.length}/36
                  </p>
                </div>
                <div>
                  <p className="text-sm text-muted-foreground">Max Possible</p>
                  <p className="text-xl font-bold">₱666</p>
                </div>
              </CardContent>
            </Card>

            <Card className="rounded-2xl shadow-sm">
              <CardContent className="p-6">
                <div className="grid grid-cols-6 gap-3">
                  {numbers.map((n) => {
                    const active = filledNumbers.includes(n);
                    return (
                      <button
                        key={n}
                        onClick={() => toggleNumber(n)}
                        className={`rounded-xl p-4 text-sm font-semibold border transition ${
                          active
                            ? "bg-teal-500 text-white border-teal-500"
                            : "bg-white hover:bg-gray-100"
                        }`}
                      >
                        {n}
                      </button>
                    );
                  })}
                </div>
              </CardContent>
            </Card>

            <div className="flex justify-end">
              <Button className="rounded-full w-14 h-14 text-xl bg-teal-500">
                <Plus />
              </Button>
            </div>

            <div className="text-center">
              <Button
                variant="outline"
                onClick={() => setScreen("login")}
                className="rounded-xl"
              >
                Log out
              </Button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
