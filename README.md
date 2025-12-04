--[=[
 d888b  db    db d888888b      .d888b.      db      db    db  .d8b.  
88' Y8b 88    88   `88'        VP  `8D      88      88    88 d8' `8b 
88      88    88    88            odD'      88      88    88 88ooo88 
88  ooo 88    88    88          .88'        88      88    88 88~~~88 
88. ~8~ 88b  d88   .88.        j88.         88booo. 88b  d88 88   88    @uniquadev
 Y888P  ~Y8888P' Y888888P      888888D      Y88888P ~Y8888P' YP   YP  CONVERTER 

designed using localmaze gui creator
]=]

local LMG2L = {};

LMG2L["ScreenGui_1"] = Instance.new("ScreenGui", game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui"));
LMG2L["ScreenGui_1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;


LMG2L["OpenButton_2"] = Instance.new("ImageButton", LMG2L["ScreenGui_1"]);
LMG2L["OpenButton_2"]["BorderSizePixel"] = 0;
-- LMG2L["OpenButton_2"]["ImageContent"] = ;
LMG2L["OpenButton_2"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["OpenButton_2"]["Image"] = [[rbxassetid://96720179320058]];
LMG2L["OpenButton_2"]["Size"] = UDim2.new(0, 82, 0, 82);
LMG2L["OpenButton_2"]["Name"] = [[OpenButton]];
LMG2L["OpenButton_2"]["Position"] = UDim2.new(0, 166, 0, 52);


LMG2L["UICorner_3"] = Instance.new("UICorner", LMG2L["OpenButton_2"]);



LMG2L["UIStroke_4"] = Instance.new("UIStroke", LMG2L["OpenButton_2"]);



LMG2L["MainFrame_5"] = Instance.new("Frame", LMG2L["ScreenGui_1"]);
LMG2L["MainFrame_5"]["BorderSizePixel"] = 0;
LMG2L["MainFrame_5"]["BackgroundColor3"] = Color3.fromRGB(92, 92, 92);
LMG2L["MainFrame_5"]["Size"] = UDim2.new(0, 600, 0, 332);
LMG2L["MainFrame_5"]["Position"] = UDim2.new(0, 322, 0, 58);
LMG2L["MainFrame_5"]["Name"] = [[MainFrame]];


LMG2L["UICorner_6"] = Instance.new("UICorner", LMG2L["MainFrame_5"]);



LMG2L["ScrollingFrame_7"] = Instance.new("ScrollingFrame", LMG2L["MainFrame_5"]);
LMG2L["ScrollingFrame_7"]["BorderSizePixel"] = 0;
LMG2L["ScrollingFrame_7"]["BackgroundColor3"] = Color3.fromRGB(27, 6, 255);
LMG2L["ScrollingFrame_7"]["Size"] = UDim2.new(0, 456, 0, 274);
LMG2L["ScrollingFrame_7"]["Position"] = UDim2.new(0, 140, 0, 54);


LMG2L["UICorner_8"] = Instance.new("UICorner", LMG2L["ScrollingFrame_7"]);



LMG2L["UIStroke_9"] = Instance.new("UIStroke", LMG2L["ScrollingFrame_7"]);



LMG2L["Frame_a"] = Instance.new("Frame", LMG2L["ScrollingFrame_7"]);
LMG2L["Frame_a"]["BorderSizePixel"] = 0;
LMG2L["Frame_a"]["BackgroundColor3"] = Color3.fromRGB(0, 113, 19);
LMG2L["Frame_a"]["Size"] = UDim2.new(0, 430, 0, 30);
LMG2L["Frame_a"]["Position"] = UDim2.new(0, 6, 0, 4);


LMG2L["UICorner_b"] = Instance.new("UICorner", LMG2L["Frame_a"]);



LMG2L["TextLabel_c"] = Instance.new("TextLabel", LMG2L["Frame_a"]);
LMG2L["TextLabel_c"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_c"]["TextSize"] = 20;
LMG2L["TextLabel_c"]["BackgroundColor3"] = Color3.fromRGB(0, 113, 19);
LMG2L["TextLabel_c"]["Size"] = UDim2.new(0, 426, 0, 30);
LMG2L["TextLabel_c"]["Text"] = [[اصف الواجهة ]];
LMG2L["TextLabel_c"]["Position"] = UDim2.new(0, 0, 0, 2);


LMG2L["UICorner_d"] = Instance.new("UICorner", LMG2L["TextLabel_c"]);



LMG2L["UIStroke_e"] = Instance.new("UIStroke", LMG2L["TextLabel_c"]);



LMG2L["UIStroke_f"] = Instance.new("UIStroke", LMG2L["Frame_a"]);



LMG2L["TextLabel_10"] = Instance.new("TextLabel", LMG2L["MainFrame_5"]);
LMG2L["TextLabel_10"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_10"]["TextSize"] = 18;
LMG2L["TextLabel_10"]["BackgroundColor3"] = Color3.fromRGB(92, 92, 92);
LMG2L["TextLabel_10"]["Size"] = UDim2.new(0, 118, 0, 42);
LMG2L["TextLabel_10"]["Text"] = [[اسم االسكربت]];


LMG2L["UICorner_11"] = Instance.new("UICorner", LMG2L["TextLabel_10"]);



LMG2L["UIStroke_12"] = Instance.new("UIStroke", LMG2L["TextLabel_10"]);



LMG2L["ScrollingFrame2_13"] = Instance.new("ScrollingFrame", LMG2L["MainFrame_5"]);
LMG2L["ScrollingFrame2_13"]["BorderSizePixel"] = 0;
LMG2L["ScrollingFrame2_13"]["BackgroundColor3"] = Color3.fromRGB(117, 117, 117);
LMG2L["ScrollingFrame2_13"]["Name"] = [[ScrollingFrame2]];
LMG2L["ScrollingFrame2_13"]["Size"] = UDim2.new(0, 128, 0, 276);
LMG2L["ScrollingFrame2_13"]["Position"] = UDim2.new(0, 6, 0, 52);


LMG2L["UICorner_14"] = Instance.new("UICorner", LMG2L["ScrollingFrame2_13"]);



LMG2L["TextButton2_15"] = Instance.new("TextButton", LMG2L["ScrollingFrame2_13"]);
LMG2L["TextButton2_15"]["BorderSizePixel"] = 0;
LMG2L["TextButton2_15"]["TextSize"] = 18;
LMG2L["TextButton2_15"]["BackgroundColor3"] = Color3.fromRGB(168, 164, 161);
LMG2L["TextButton2_15"]["Size"] = UDim2.new(0, 112, 0, 36);
LMG2L["TextButton2_15"]["Text"] = [[تاب]];
LMG2L["TextButton2_15"]["Name"] = [[TextButton2]];
LMG2L["TextButton2_15"]["Position"] = UDim2.new(0, 2, 0, 50);


LMG2L["UICorner_16"] = Instance.new("UICorner", LMG2L["TextButton2_15"]);



LMG2L["UIStroke_17"] = Instance.new("UIStroke", LMG2L["TextButton2_15"]);



LMG2L["TextButton4_18"] = Instance.new("TextButton", LMG2L["ScrollingFrame2_13"]);
LMG2L["TextButton4_18"]["BorderSizePixel"] = 0;
LMG2L["TextButton4_18"]["TextSize"] = 18;
LMG2L["TextButton4_18"]["BackgroundColor3"] = Color3.fromRGB(168, 164, 161);
LMG2L["TextButton4_18"]["Size"] = UDim2.new(0, 112, 0, 36);
LMG2L["TextButton4_18"]["Text"] = [[تاب]];
LMG2L["TextButton4_18"]["Name"] = [[TextButton4]];
LMG2L["TextButton4_18"]["Position"] = UDim2.new(0, 2, 0, 136);


LMG2L["UICorner_19"] = Instance.new("UICorner", LMG2L["TextButton4_18"]);



LMG2L["UIStroke_1a"] = Instance.new("UIStroke", LMG2L["TextButton4_18"]);



LMG2L["TextButton3_1b"] = Instance.new("TextButton", LMG2L["ScrollingFrame2_13"]);
LMG2L["TextButton3_1b"]["BorderSizePixel"] = 0;
LMG2L["TextButton3_1b"]["TextSize"] = 18;
LMG2L["TextButton3_1b"]["BackgroundColor3"] = Color3.fromRGB(168, 164, 161);
LMG2L["TextButton3_1b"]["Size"] = UDim2.new(0, 112, 0, 36);
LMG2L["TextButton3_1b"]["Text"] = [[تاب]];
LMG2L["TextButton3_1b"]["Name"] = [[TextButton3]];
LMG2L["TextButton3_1b"]["Position"] = UDim2.new(0, 2, 0, 92);


LMG2L["UICorner_1c"] = Instance.new("UICorner", LMG2L["TextButton3_1b"]);



LMG2L["UIStroke_1d"] = Instance.new("UIStroke", LMG2L["TextButton3_1b"]);



LMG2L["TextButton_1e"] = Instance.new("TextButton", LMG2L["ScrollingFrame2_13"]);
LMG2L["TextButton_1e"]["BorderSizePixel"] = 0;
LMG2L["TextButton_1e"]["TextSize"] = 18;
LMG2L["TextButton_1e"]["BackgroundColor3"] = Color3.fromRGB(168, 164, 161);
LMG2L["TextButton_1e"]["Size"] = UDim2.new(0, 112, 0, 36);
LMG2L["TextButton_1e"]["Text"] = [[تاب]];
LMG2L["TextButton_1e"]["Position"] = UDim2.new(0, 2, 0, 8);


LMG2L["UICorner_1f"] = Instance.new("UICorner", LMG2L["TextButton_1e"]);



LMG2L["UIStroke_20"] = Instance.new("UIStroke", LMG2L["TextButton_1e"]);



LMG2L["UIStroke_21"] = Instance.new("UIStroke", LMG2L["ScrollingFrame2_13"]);



LMG2L["TextLabel2_22"] = Instance.new("TextLabel", LMG2L["MainFrame_5"]);
LMG2L["TextLabel2_22"]["BorderSizePixel"] = 0;
LMG2L["TextLabel2_22"]["TextSize"] = 18;
LMG2L["TextLabel2_22"]["BackgroundColor3"] = Color3.fromRGB(92, 92, 92);
LMG2L["TextLabel2_22"]["Size"] = UDim2.new(0, 118, 0, 42);
LMG2L["TextLabel2_22"]["Text"] = [[v1 | ZHYO]];
LMG2L["TextLabel2_22"]["Name"] = [[TextLabel2]];
LMG2L["TextLabel2_22"]["Position"] = UDim2.new(0, 122, 0, 2);


LMG2L["UICorner_23"] = Instance.new("UICorner", LMG2L["TextLabel2_22"]);



LMG2L["UIStroke_24"] = Instance.new("UIStroke", LMG2L["TextLabel2_22"]);



LMG2L["UIStroke_25"] = Instance.new("UIStroke", LMG2L["MainFrame_5"]);




return LMG2L["ScreenGui_1"], require;
